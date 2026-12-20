# CatMUSIC

Console de áudio para eventos em Windows x64. Baixe o [instalador do CatMUSIC](https://github.com/othierre/catmusic/releases/latest/download/CatMUSIC-Setup.exe) para Windows 10 ou 11 x64. Ele cria atalhos no menu Iniciar e na área de trabalho e instala o Microsoft Visual C++ x64 quando necessário.

A partir da versão 0.2.0, o aplicativo consulta os Releases e avisa quando há uma versão nova. Para conferir manualmente, abra **Visual → Atualizações**.

## Para publicar uma versão

1. Aumente a versão em Cargo.toml e compile com cargo build --locked --release --bin catmusic.
2. Crie um Release com a mesma versão. Uma compilação 0.2.1 usa a tag v0.2.1.
3. Gere CatMUSIC-Setup.exe com Inno Setup. Anexe CatMUSIC-Setup.exe, catmusic.exe e LICENCAS.txt. Publique como Release estável e marque **Set as the latest release**.

O arquivo LICENCAS.txt de cada Release lista os componentes, suas licenças e os links para cada versão do código-fonte de terceiros. O CatMUSIC incorpora [Symphonia 0.5.5](https://github.com/pdeljanov/Symphonia/tree/v0.5.5), sob MPL 2.0.