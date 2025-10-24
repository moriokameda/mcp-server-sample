# MCP サーバー処理フロー

このドキュメントでは `src/index.ts` に実装されているサーバーの処理手順をより詳細に解説します。サーバー起動からツール呼び出しまでの流れを段階的に追いかけます。

## 1. サーバーの初期化

```typescript
const server = new Server(
    {
        name: "weather",
        version: "1.0.0",
    },
    {
        capabilities: {
            tools: {},
        },
    },
);
```
上記コード【F:src/index.ts†L12-L23】で `Server` インスタンスを生成します。第1引数ではサーバー自身の名前やバージョンを指定し、第2引数ではサーバーが提供する機能を宣言します。ここでは `capabilities.tools` に空オブジェクトを渡しており、後続のハンドラでツール一覧を返すことで実際のツールを登録します。

この段階ではまだサーバーは外部と通信しておらず、設定のみを行っています。

## 2. 利用可能なツール一覧の返却

```typescript
server.setRequestHandler(ListToolsRequestSchema, async () => {
    return {
        tools: [
            {
                name: "get_forecast",
                description: "Get weather forecast for a location",
                inputSchema: {
                    type: "object",
                    properties: {
                        latitude: { type: "number" },
                        longitude: { type: "number" },
                    },
                },
            },
        ],
    };
});
```
このハンドラ【F:src/index.ts†L65-L88】は MCP クライアントからツール一覧を要求されたときに実行され、`get_forecast` ツールの情報を返します。

返却される各ツールオブジェクトは次のような構成になっています。

- `name`: ツールを識別するための一意の名前。
- `description`: ツールの目的を説明するテキスト。LLM などのクライアントが選択する際のヒントになります。
- `inputSchema`: ツールが受け取る引数を JSON Schema 形式で定義したオブジェクト。ここでは `latitude` と `longitude` の2つの数値パラメータを要求しています。

以上の情報をクライアントに送ることで、どのようなツールが利用できるのかを知らせます。

## 3. ツール呼び出しの処理

```typescript
server.setRequestHandler(CallToolRequestSchema, async (request) => {
    if (request.params.name !== "get_forecast") {
        throw new Error("Unknown prompt");
    }

    const { latitude, longitude } = request.params.arguments as { latitude: number, longitude: number };

    const pointsUrl = `${NWS_API_BASE}/points/${latitude.toFixed(4)},${longitude.toFixed(4)}`;
    const pointsData = await makeNWSRequest<PointsResponse>(pointsUrl);
    if (!pointsData) {
        return { /* エラーメッセージ */ };
    }

    const forecastUrl = pointsData.properties?.forecast;
    if (!forecastUrl) {
        return { /* エラーメッセージ */ };
    }

    const forecastData = await makeNWSRequest<ForecastResponse>(forecastUrl);
    if (!forecastData) {
        return { /* エラーメッセージ */ };
    }

    const periods = forecastData.properties?.periods || [];
    if (periods.length === 0) {
        return { /* エラーメッセージ */ };
    }

    // 予報の整形
    const formattedForecast = periods.map((period: ForecastPeriod) =>
        [
            `${period.name || "Unknown"}:`,
            `Temperature: ${period.temperature || "Unknown"}°${period.temperatureUnit || "F"}`,
            `Wind: ${period.windSpeed || "Unknown"} ${period.windDirection || ""}`,
            `${period.shortForecast || "No forecast available"}`,
            "---",
        ].join("\n"),
    );

    const forecastText = `Forecast for ${latitude}, ${longitude}:\n\n${formattedForecast.join("\n")}`;

    return {
        content: [
            {
                type: "text",
                text: forecastText,
            },
        ],
    };
});
```
このハンドラ【F:src/index.ts†L91-L170】は `get_forecast` ツールの呼び出しを処理します。緯度と経度から NWS API を利用して天気予報を取得し、フォーマットして返します。

処理の大まかな流れは次のとおりです。

1. リクエストからツール名と引数を取得し、`name` が `get_forecast` であることを確認。
2. `latitude` と `longitude` を用いて NWS API の `/points/{lat},{lon}` を呼び出し、地点情報を取得。
3. 取得した地点情報から `forecast` URL を取り出し、その URL に対して再度リクエストを送って予報データを取得。
4. 予報データ中の `periods` 配列をループし、気温や風向きなどの情報を文字列として整形。
5. 整形結果を MCP のレスポンスフォーマットにしてクライアントへ返却。

## 4. サーバーの起動

```typescript
const transport = new StdioServerTransport();
await server.connect(transport);
```
最後に【F:src/index.ts†L173-L174】で `StdioServerTransport` を使ってサーバーを標準入出力に接続し、MCP クライアントからの通信を待ち受けます。

以上が MCP サーバーの処理の流れです。
