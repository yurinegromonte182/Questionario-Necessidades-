# Questionário Habitacional · App de Campo

Aplicativo em um único `index.html` (com `sw.js` para uso offline) para aplicação do questionário de programa de necessidades em campo, criação de pontos coloridos sobre o satélite do Google e exportação em Shapefile (`.zip` UTF-8), JSON e CSV.

## Arquivos
- `index.html`: interface, questionário completo, mapa em satélite (Google Maps JavaScript API), armazenamento local (`localForage`/IndexedDB), exportador de Shapefile (WGS 84 + `.cpg` UTF-8), backup/importação JSON e camada GeoJSON opcional.
- `sw.js`: service worker para manter o app acessível sem internet (não armazena imagens de satélite do Google).

## Como publicar no GitHub Pages
1. No repositório, acesse **Settings → Pages**.
2. Em **Source**, selecione **Deploy from a branch**, branch `main` e pasta `/ (root)`.
3. Salve e aguarde o link HTTPS ser gerado (o GPS do navegador exige HTTPS).

## Configuração da chave do Google Maps
1. Crie uma chave da **Maps JavaScript API** no Google Cloud Console (com conta de faturamento ativa; confira a cota gratuita vigente).
2. **Restrinja a chave** pelo referrer HTTP ao endereço do seu GitHub Pages (ex.: `https://yurinegromonte182.github.io/Questionario-Necessidades-/*`).
3. Abra o app no celular, toque no ícone de engrenagem (⚙️) e cole a chave. Ela fica salva apenas no aparelho.

## Cores e simbologia no QGIS
| Resposta final | Cor no app | Valor no campo `STATUS` |
| --- | --- | --- |
| Quer sair da casa | Vermelho | `SAIR` |
| Quer ficar | Verde | `FICAR` |
| Está em dúvida | Amarelo | `DUVIDA` |

O shapefile não guarda cores. No QGIS: **Propriedades da camada → Simbologia → Categorizado → Valor: `STATUS`**.

O ZIP gerado já inclui o arquivo `.cpg` com `UTF-8` e o `.prj` em **WGS 84 (EPSG:4326)**, garantindo acentos corretos no QGIS.

## Cuidados em campo
- **Offline:** sem internet, o app continua permitindo responder ao questionário e capturar a coordenada pelo GPS. O satélite e os pontos voltam a aparecer quando a conexão retornar.
- **Backup:** limpar o navegador apaga os dados. Exporte o `.json` ao final de cada dia.
- **Vários entrevistadores:** junte os arquivos `.json` de diferentes celulares na aba **Exportar → Importar JSON** (sem duplicar IDs).
- **LGPD:** peça consentimento antes da entrevista, permita recusar perguntas sensíveis e nunca publique arquivos de dados junto com este repositório.
