# DartVision - Updates

Repositório usado só para publicar as atualizações do DartVision que as
estações (kiosk) baixam sozinhas pela internet.

## Como publicar uma nova versão

1. Gere o `.whl` da nova versão do DartVision (o pacote Python de sempre).
2. Aqui no GitHub, vá em **Releases → Draft a new release**.
3. Escolha uma tag, por exemplo `v1.4.3` (sempre começando com `v` + a versão).
4. Anexe **só o arquivo `.whl`** nesse release (nada mais precisa ser anexado).
5. Clique em **Publish release**.

Pronto. Um workflow automático (`.github/workflows/manifest.yml`) roda sozinho
assim que o release é publicado: ele baixa o `.whl`, calcula o sha256 e gera
um `manifest.json` (com versão, link e sha256), e anexa esse `manifest.json`
ao mesmo release - sem precisar fazer nada manual.

## Link para colar no painel do operador (uma única vez)

No painel do operador de cada estação, no card "Software update", campo
"Save link", cole:

```
https://github.com/<SEU_USUARIO>/<ESTE_REPOSITORIO>/releases/latest/download/manifest.json
```

Esse link sempre aponta para o `manifest.json` do **release mais recente**
publicado - então você só precisa colar isso **uma vez**, em cada estação.
Toda vez que você publicar um release novo (passos acima), as estações vão
encontrar a atualização automaticamente na próxima vez que alguém apertar
"Check now" no painel (com o PIN).

## Importante

- Nunca suba a pasta `admin/` do DartVision aqui (ela tem a chave de emissão
  de licenças). Este repositório é só para os pacotes `.whl` de atualização,
  nunca para o código-fonte completo do app.
- Mantenha o repositório **privado**.
