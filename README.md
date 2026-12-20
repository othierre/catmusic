# CatMUSIC

Console de áudio para eventos em Windows x64. Baixe catmusic.exe na aba [Releases](https://github.com/othierre/catmusic/releases/latest) e execute o arquivo de uma pasta em que você possa gravar.

A partir da versão 0.2.0, o aplicativo consulta os Releases e avisa quando há uma versão nova. Para conferir manualmente, abra **Visual → Atualizações**.

## Para publicar uma versão

1. Aumente a versão em Cargo.toml e compile com cargo build --locked --release --bin catmusic.
2. Crie um Release com a mesma versão. Uma compilação 0.2.1 usa a tag v0.2.1.
3. Anexe o executável Windows x64 como catmusic.exe. Publique como Release estável e marque **Set as the latest release**.

O arquivo LICENCAS.txt de cada Release lista os componentes, suas licenças e os links para cada versão do código-fonte de terceiros. O CatMUSIC incorpora [Symphonia 0.5.5](https://github.com/pdeljanov/Symphonia/tree/v0.5.5), sob MPL 2.0.