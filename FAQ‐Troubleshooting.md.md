# FAQ & Troubleshooting

Q: O que fazer se o upload de PDF falhar?
A: Verifique o tamanho do arquivo, permissões do bucket S3, logs do worker e se `pdftoppm` está instalado no container do worker.

Q: Por que o viewer não aparece embora o backend dê 200 no metadata?
A: Verifique `settings.CDN_URL` e se os tiles esperados existem em S3 (`tiles/{build_id}/{page}`). Confira CORS no bucket/CDN.

Q: Como faço rollback de um deploy?
A: Reimplante a imagem de container da tag anterior. Use tags imutáveis e CI que mantenha histórico de imagens.

Q: Como reduzir custo de armazenamento de tiles?
A: Aplicar lifecycle rules no S3 (transição para infrequent access / Glacier), compressão e purga de builds antigos conforme retenção definida.

Problemas comuns e soluções rápidas
- Erro Tesseract (runtime): falta de binário ou dependência nativa; verifique Dockerfile do worker.
- YOLO falhando por falta de GPU: rodar no modo CPU (mais lento) ou provisionar instâncias GPU.