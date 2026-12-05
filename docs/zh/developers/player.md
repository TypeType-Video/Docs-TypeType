# 播放器

[TypeType-Player](https://github.com/TypeType-Video/TypeType-Player) 即 `@typetype/mse`，是网页应用通过服务器的
SABR 会话播放 YouTube 所用的引擎。它没有界面，也没有运行时依赖。

## 它做什么 {#role}

- 加载 SABR 清单和所选格式的初始化分段。
- 把分段调度进 Media Source Extensions，前向和后向缓冲都有上限。
- 处理启动、跳转、画质切换、纯音频模式，以及会话过期后的恢复。
- 通过事件和 `snapshot()` 报告自身状态。

## 使用 {#usage}

```sh
npm install @typetype/mse
```

```ts
import { TypeTypeMsePlayer } from "@typetype/mse";

const engine = new TypeTypeMsePlayer(videoElement, {
  endpoint: "/api",
  videoId: "VIDEO_ID",
  videoItag: 137,
  audioItag: 140,
  audioTrackId: null,
  startTimeMs: 0,
  headers: { Authorization: `Bearer ${token}` },
});

engine.on("state", (event) => console.log(event.state));
await engine.load();
await engine.play();
```

不再使用播放器时调用 `destroy()`。

## 开发 {#develop}

```sh
bun install --frozen-lockfile
bun run check
bun run test:coverage
bun run build
```

## 发布 {#publication}

`release.yml` 根据 `npm-v<version>` 标签把包发布到 npm 和 JSR，且仅当被打标签的提交位于 `main` 上时才会发布。
该仓库只有 `dev` 和 `main`：每次发布都是正式发布。网页版本会锁定它测试时所用的确切版本。
