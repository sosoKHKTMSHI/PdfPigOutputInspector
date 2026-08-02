# PdfPig Output Inspector

Aplicativo Windows x64, local e offline, para analisar e comparar os outputs gerados pelo PdfPig. Esta pasta contém a distribuição publicada, pronta para execução, e não o código-fonte do projeto.

## Uso

Execute `PdfPigOutputInspector.exe` no Windows x64. O aplicativo não usa OCR, rede, telemetria ou banco de dados.

## Resultados analisados

- `page.Text`;
- `ContentOrderTextExtractor` em três configurações;
- letras/glifos em JSONL;
- palavras do extrator padrão;
- palavras do `NearestNeighbourWordExtractor`;
- linhas e células reconstruídas por geometria mínima;
- blocos `DocstrumBoundingBoxes` com ordem de leitura;
- candidatos a matrizes de 3 a 8 colunas;
- HTML espacial por página;
- manifesto, diagnósticos e hashes SHA-256.

## Integridade

O arquivo `SHA256SUMS.txt` contém os hashes SHA-256 dos arquivos da distribuição.

## Licença

As licenças das dependências incluídas estão em `licenses/`. A licença do aplicativo deve ser definida pelo autor do projeto.
