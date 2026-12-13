<p align="center">
  <img src="assets/banner.svg" alt="TypeType" width="100%">
</p>

You want to know the current position of TypeType about AI ? Go check [this](https://github.com/TypeType-Video/TypeType/blob/dev/AI_TRANSPARENCY.md).

Want to chat with us? Go to [Discord](https://discord.gg/SqgqYRFJvW) or [Lemmy](https://blorp.lemmy.zip/home/c/TypeType@lemmy.zip), you're welcome there :)

# TypeType Documentation

Everything about TypeType in one place: how to use it, how to host it, and how to build on it.

**Read it at [typetype-video.github.io/Docs-TypeType](https://typetype-video.github.io/Docs-TypeType/)**, in English, Français, Deutsch, Español and 简体中文.

## Start here

- **[Use TypeType](https://typetype-video.github.io/Docs-TypeType/guide/)**: watching, search, accounts, libraries, settings, privacy and content controls.
- **[Host your instance](https://typetype-video.github.io/Docs-TypeType/self-hosting/introduction)**: install, configure, update and troubleshoot your own server.
- **[Move to the Go server](https://typetype-video.github.io/Docs-TypeType/self-hosting/migrate-to-go)**: the Kotlin server is archived and gets no more updates, so every case is explained step by step.
- **[Add plugins](https://typetype-video.github.io/Docs-TypeType/self-hosting/plugins)**: extend an instance with new services and account plugins.
- **[Build on TypeType](https://typetype-video.github.io/Docs-TypeType/developers/)**: local setup, server internals, API reference, apps and plugin guides.
- **[Project](https://typetype-video.github.io/Docs-TypeType/project/)**: architecture, repositories, releases and community acknowledgements.

Found something wrong or missing? Open an issue in the [main TypeType repository](https://github.com/TypeType-Video/TypeType/issues).

## Run it locally

You need [Bun](https://bun.sh).

```sh
bun install
bun run docs:dev
```

The site opens at `http://localhost:5173`. Run `bun run docs:build` to check the production build.

Pages live in `docs/`, with one folder per language (`docs/fr`, `docs/de`, `docs/es`, `docs/zh`). Navigation and sidebars are in `docs/.vitepress/config.mts`. Read [CONTRIBUTING.md](CONTRIBUTING.md) before editing.

## License

TypeType Documentation is licensed under the [MIT License](LICENSE).
