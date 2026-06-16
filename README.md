# ytune-cef-spike

Protótipo isolado para validar se o [cef-rs](https://github.com/tauri-apps/cef-rs) (bindings
Rust pro Chromium Embedded Framework, mantido pelo time do Tauri) compila e renderiza
`music.youtube.com` via off-screen rendering (OSR) no macOS.

## Por quê

O ytune usa WKWebView (WebView nativo do Tauri no macOS) pra carregar o YouTube Music. O Google
bloqueia o login OAuth dentro de WKWebView desde 2021 (política anti-phishing, não é bug). O
Chromium não é bloqueado. Este spike testa se conseguimos trocar o motor de renderização da janela
principal do ytune por CEF (Chromium) só no macOS, mantendo Windows/Linux como estão.

## Status

🚧 Fase 1 — provar que compila e roda no CI (macOS), antes de tentar integrar com o app real.

Não integrado ao ytune ainda. Não usa a bridge JS (`inject.js`) do ytune — isso é fase 2,
depois de validar a base.

## Arquitetura

- `winit` cria a janela nativa real (não o CEF — isso evita o conflito de `NSApplication` que
  existe no modo "windowed" do CEF)
- CEF roda em modo *off-screen rendering*: renderiza pixels num buffer
- `wgpu` desenha esse buffer na superfície da janela do `winit`

Baseado quase 1:1 no exemplo [`osr`](https://github.com/tauri-apps/cef-rs/tree/main/examples/osr)
do próprio cef-rs, só trocando a URL carregada para `https://music.youtube.com`.

## Build

Só builda no macOS (CI configurado em `.github/workflows/build.yml`, roda em `macos-latest`
pra `aarch64-apple-darwin` e `x86_64-apple-darwin`). Primeira build é lenta — o `cef-dll-sys`
baixa o binário do CEF (~170MB+) e compila o wrapper C++ via cmake.
