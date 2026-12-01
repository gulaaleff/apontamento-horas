<p align="center"><img src="icon-192.png" width="96" alt=""></p>

# apontei.

Programa pessoal de apontamento de horas por chamado, feito para consultor que precisa separar hora normal de hora excedente antes de lançar no sistema oficial da consultoria (Liveops).

**Endereço:** https://gulaaleff.github.io/apontamento-horas/  
**Versão atual:** 7.6 (30/11/2026)

## O que faz
- **Apontamento por chamado:** início, fim, chamado e descrição, com cronômetro Iniciar/Parar e lançamento da jornada padrão em um clique.
- **Classificação automática:** até 8h no dia útil é hora normal; o que passa disso, fim de semana e feriado de São Paulo (nacionais, estaduais e municipais) é excedente. O dia é recalculado a cada alteração.
- **Chat Pontual:** lança e consulta horas escrevendo em português ("aponta 8h hoje", "2h de HE ontem", "8h de 01/09 a 12/09", "quanto falta para fechar o mês"), sempre com confirmação antes de gravar.
- **Controle do Liveops:** marcação diária de "lançado", aviso quando o dia muda depois da marcação e lista de pendências.
- **Folga remunerada:** usa HE do próprio mês para folga de dia inteiro, das mais antigas para as mais recentes.
- **Relatórios:** por dia, semana, mês e chamado; meta de horas normais do mês; gráfico de comparação mensal; exportação em CSV.
- **Alerta de fim de expediente** com notificação do Windows.
- **Instalável como app** no Edge ou no Chrome ("Instalar este site como aplicativo"), com nome e ícone próprios.

## Como funciona
- Um único `index.html` (HTML, CSS e JavaScript), publicado no GitHub Pages.
- Dados no Supabase, com regras de acesso por usuário (RLS) e sincronização entre dispositivos. Acesso por e-mail cadastrado.
- A chave publicada no HTML é a chave pública (publishable) do Supabase; a segurança vem das regras de acesso no banco.

## Arquivos
| Arquivo | Para que serve |
|---|---|
| `index.html` | O programa inteiro |
| `manifest.webmanifest` | Nome, cores e ícones para instalar como app |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Ícone do app |

## Identidade visual
| Elemento | Valor |
|---|---|
| Ícone | 9 blocos: 8 claros (horas normais) e 1 âmbar (excedente) |
| Grafite | `#16181D` (topo, aba ativa) |
| Índigo | `#4338CA` (horas normais, botões) |
| Âmbar | `#F5A524` (excedente, cronômetro) |
| Fontes | Space Grotesk (títulos), IBM Plex Sans (textos), IBM Plex Mono (números) |

## Publicar uma nova versão
1. Add file → Upload files → arrastar os arquivos alterados.
2. Commit changes direto na `main`.
3. O GitHub Pages atualiza em 1 a 2 minutos.
4. Se o app estiver instalado e o nome ou o ícone mudarem: desinstalar em `edge://apps` e instalar de novo pelo site.

## Histórico de versões
| Versão | Data | Mudanças |
|---|---|---|
| 7.6 | 30/11/2026 | Identidade visual apontei. e instalação como app |
| 7.5 | 16/11/2026 | Chat faz contas: somas por período, médias, meta do mês, comparação, valor em R$ e calculadora |
| 7.4 | 13/11/2026 | Relatórios descontam HE usadas em folga; escolha dos dias de HE da folga |
| 7.3 | 13/11/2026 | Folga remunerada compensando HE |
| 7.2 | 24/10/2026 | Acesso só com e-mail |
| 7.1 | 09/10/2026 | Coluna "Apontado" no relatório por dia |
| 7.0 | 09/10/2026 | Gráfico mensal, alerta de fim de expediente, status do dia e novidades por versão |
| 6.0 | 09/10/2026 | Jornada sem intervalo |
| 5.0 | 09/10/2026 | Quadros de horas que faltam no mês e de pendências no Liveops |
| 4.0 | 17/09/2026 | Chat lança horas em vários dias |
| 3.0 | 16/09/2026 | Chamado padrão, HE pelo chat, marcação no Liveops |
| 2.0 | 16/09/2026 | Primeira versão |

O histórico detalhado aparece no próprio programa, em Configurações → Sobre o programa → Ver novidades.
