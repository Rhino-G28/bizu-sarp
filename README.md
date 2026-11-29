# Bizu do Operador SARP

Aplicativo de apoio ao operador de SARP Categoria 0 (DJI Mavic 3 Pro, Air 2S e Mini 2). Funciona no celular, no tablet e no computador, com e sem internet.

**Acesse:** https://rhino-g28.github.io/bizu-sarp/

| | |
|---|---|
| **Versão** | 1.3 |
| **Atualizado em** | 29/11/2026 |
| **Desenvolvido por** | Sgt Emanuel Santos |
| **Direitos autorais** | © 2026 Sgt Emanuel Santos |

## O que o app tem

- Ficha de Gerenciamento do Risco (FGR) com cálculo e PDF
- Planejamento do voo: quando calibrar bússola e IMU, regra de bateria da missão e o que conferir no DJI Fly; missão em 6 etapas, mapa real com as camadas do DECEA, aeródromos e helipontos perto da área, Altura AGL e impressão em 2 folhas A4
- "Estou apto a voar?" antes da FGR e Caderneta do operador (voos, horas e baterias)
- Check list de voo por fase (montagem, pré-voo, intervoo, pós-voo, desmontagem) para cada modelo
- Aprender: conhecimentos gerais, teoria de voo (com os sensores ilustrados), tráfego aéreo (classes do espaço aéreo, serviços ATS e alerta, espaços condicionados, como ler a carta aeronáutica, FRZ de aeródromo e heliponto, sinais luminosos da torre, comparação VLOS, EVLOS, BVLOS e FPV com cenas animadas e modelos DJI com projeto autorizado pela ANAC), rádio e fraseologia (alfabeto fonético e testes de rádio), SARPAS (cadastros, pedido de voo, categoria e prazo, operação aérea especial e registro em até 24 h), LEDs e bateria, e glossário com mais de 150 siglas
- Pilotagem: comandos do controle em Modo 2, régua de alturas dos obstáculos, sensores, AirSense (ADS-B), Home Point, manobras da FRVI e manobras de filmagem
- Voo BVLOS: requisitos, prazos, vigilância do espaço aéreo e checklist
- Registro de panes, conduta em pane e rascunho de RELPREV
- Relatório de voo em PDF e relatório completo: capa com resumo, planejamento (com o mapa da área), FGR, check list, panes e ocorrências, voos do dia da Caderneta e assinaturas num PDF só
- Ficha de avaliação de voo (FRVI) por instruendo, com cópia de segurança
- Meteorologia (brief MET, vento × drone e links) e normas atualizadas pela ICA 100-40 de 2026: quem cuida de quê (ANAC, ANATEL, DECEA, JJAER e Exército), cadastro SARP SMEM × ARP não SMEM, responsabilidades por função, normas do Exército e quadro da EB70-N-13.001 com o que vale para o operador

## Condições de uso

1. **Uso livre para instrução e consulta**, em qualquer OM, sem custo.
2. **Não é permitido alterar o conteúdo** nem **redistribuir versões modificadas**, no todo ou em parte.
3. Compartilhe sempre **o link oficial acima** ou o arquivo **sem alterações**.
4. Mantenha a identificação do autor, a versão e este aviso.
5. Para pedir uma correção, sugerir melhoria ou solicitar autorização para outro uso, fale com o autor.

A organização, o texto, o código e as ilustrações são do autor. Normas, fichas de avaliação, manuais e demais documentos citados pertencem às respectivas fontes oficiais (DECEA, ANAC, CIAvEx, DJI e outras) e são referenciados apenas para consulta.

## Aviso importante

Este é um **material de apoio**. Ele **não substitui** manuais, normas, instruções e ordens oficiais, nem a orientação do instrutor. Em caso de divergência, vale sempre o documento oficial mais recente.

## Privacidade

Os dados preenchidos (check list, fichas, contatos, relatórios) ficam **só no aparelho** de quem usa. Nada é enviado pela internet. Limpar os dados do navegador apaga essas informações; na Ficha de avaliação use **Exportar fichas** para guardar uma cópia.

## Como instalar no celular

- **Android (Chrome):** abra o link › menu **⋮** › **Adicionar à tela inicial**.
- **iPhone (Safari):** abra o link › **Compartilhar** › **Adicionar à Tela de Início**.
- **Computador (Chrome ou Edge):** abra o link › ícone de instalar na barra de endereço.

Depois de instalado, o app abre sem internet. Quando houver versão nova, ela é baixada sozinha na próxima vez que o app for aberto com internet.

## Arquivos deste repositório

| Arquivo | Para que serve |
|---|---|
| `index.html` | O aplicativo completo |
| `sw.js` | Faz o app funcionar sem internet |
| `manifest.json` | Nome, ícone e cores do app instalado |
| `icon-192.png`, `icon-512.png` | Ícones |
| `README.md` | Este arquivo |

## Histórico de versões

| Versão | Data | Principais mudanças |
|---|---|---|
| 1.3 | 23/11/2026 | Nova aba Voo BVLOS (pode ou não, linha do tempo do pedido, vigilância por classe do espaço aéreo, checklist e o que fazer se der errado); planejamento da área de voo com mapa real (mapa, satélite e relevo), camadas do DECEA (GeoAISWEB), desenho de círculo, retângulo ou polígono com área e coordenadas, atalho para o mapa público do DASA e para NOTAM, cartas e METAR do aeródromo; precisa de internet; quadro de classificação do Exército conferido; setas nos pinos do Modo 2; local de pouso em laranja no acionamento dos rotores; categoria certificada no verificador; perfil da FRZ do aeródromo (ZAD) com avião em aproximação; verificador de categoria redesenhado; destaque na operação aérea especial; Altura AGL com o caso de decolar do topo do morro; normas do EB de 2026 (SIPAAerEx EB20-N-03.003, logística SARP do COLOG EB40-N-40.402 e outras) e “Aconteceu algo?” atualizado; menos repetição entre cards; DJI Air 2S no lugar do Mavic Air 2, com os dados do manual (vento 10,7 m/s, RTH de segurança após 6 s, modo Cine, sensores, LEDs e AirSense); novos cards: Quem cuida de quê (ANAC, ANATEL, DECEA, JJAER e Exército), Categorias aberta, específica e certificada com verificador, cadastro SARP SMEM × ARP não SMEM (SISANT), Quem responde pelo quê (OM, piloto, observador, equipe, Cmt e Of Prevenção), Altura AGL com calculadora (prédio e morro) e Operação aérea especial com verificador; Comparação VLOS, EVLOS, BVLOS e FPV com quatro cenas animadas e tabela com altura, distância e o que dizem ANAC (RBAC 100), DECEA (ICA 100-40) e Exército (EB70-N-13.001); modelos DJI com projeto autorizado pela ANAC (VLOS, EVLOS e BVLOS) e a lista completa da ANAC; correção: FPV só conta como BVLOS sem observador; cores com mais contraste (WCAG AA); animações pausam fora da tela para poupar bateria; descrições das figuras para leitor de tela; PDFs sem as abas de navegação; planejamento da área de voo em 4 etapas (Área, Camadas, Dados, Conferir) com aviso e atalhos quando o mapa não carrega e zoom automático no círculo; foto própria no topo das seções Voo, Aprender e Instrutor; botão Início do mesmo tamanho dos demais; conferência geral: contraste do modo escuro (FGR, áreas do espaço aéreo, categorias, botões verdes), link do RINDAT em https; "Estou apto a voar?" antes da FGR (N Op 2.2.4 e 2.5); nova aba Voo 6 Caderneta do operador (voos, horas, baterias, limite do Quadro 2-1, planilha CSV); visual mais moderno (títulos e números); BVLOS: "Quem vigia o céu em volta" refeito em 4 camadas (segregar, coordenar, vigiar, alertar) com figura animada militares x radar (drone e helicóptero realistas, sobre foto aérea, piloto marcado com o controle); Altura AGL com foto real (nos morros a foto é o próprio morro, ajustada às alturas); check list (montagem): "Como baixar o mapa offline" no controle, por modelo; planejamento: aeródromos e helipontos mais perto da área desenhada (base OurAirports, com distância e direção); registro no SARPAS em até 24 h após o voo (ICA art. 57 §3º); motivos de recusa do SARPAS (art. 56); planejamento da missão em 6 etapas; reconhecimento do local; apps SunCalc/Sun Surveyor, Google Earth e Flightradar24; índice "Nesta aba" nas abas longas e botão de voltar ao topo; nova aba Voo "0 Planejar" (planejamento da missão, mapa, aeródromos próximos e Altura AGL saíram de Tráfego); busca geral no app (botão Buscar e tecla /); seções na ordem Aprender, Voo, Instrutor; aviso automático de nova versão; fotos recomprimidas (app ~0,5 MB menor); tela "Sobre o app"; Vento × drone na Meteorologia; limite de vento do Mini 2 corrigido (8,5 a 10,5 m/s); impressão do planejamento em 2 folhas A4 paisagem (folha 1: mapa grande com grade; folha 2: área, aeródromos, dados da missão com altura segura, altura e ponto do RTH e pousos secundários, e reconhecimento do local para anexar ao relatório; mapa impresso como imagem, compatível com Firefox; PDF com o nome "Planejamento da área de voo"; símbolos de cartografia militar na tabela de pontos); revisão geral: referências e datas corrigidas, link do Hover removido; reorganização: abas novas em Aprender, SARPAS (passo a passo do pedido, categoria e prazo, operação aérea especial e registro em até 24 h) e Rádio (fraseologia, alfabeto e testes de rádio); Normas só com a legislação; carta aeronáutica em Tráfego; orientações da FGR no fim da ficha; nota "Não confunda" (Catg 0 é o equipamento, a categoria é do voo); Panes abre na Conduta em pane; aba LEDs e bateria; espaço entre os cartões de Aprender e de Pilotagem; botão "Gerar relatório completo" no Relatório (um PDF com capa e resumo, planejamento com o mapa da área, FGR, check list, panes e ocorrências, voos do dia da Caderneta e assinaturas); cartão "Equipamento" em Voo › 0 Planejar (bússola a mais de 50 km ou 30 dias sem voar, IMU só quando precisar, % de retorno e pouso definida no briefing); "Fale com o projeto" em Início › Sobre (sugestão, erro ou dúvida por e-mail, com versão e aba preenchidas); categoria da operação: prazo com o inciso do art. 57 (30 min, 4 ou 8 dias também na certificada), exceção da área de segurança e texto da certificada revisado; Reconhecimento do local em cartão próprio em Voo › 0 Planejar (funciona sem internet, com o motivo de cada item); cartão "Material para levar para a missão" (energia, reserva, comunicação e documentos: RBAC 100.601 e cartilha Drone Consciente do DECEA); RBAC 100 com a Resolução ANAC nº 805/2026 (vigência desde 16/06/2026 e prova da ANAC exigida a partir de 01/01/2027); SARPAS: área adequada e consulta de voo autorizado; Normas: Constituição, art. 5º, X (intimidade e imagem); cartões Reconhecimento do local, Equipamento e Material fechados, abrem ao tocar no título; "Previsão do tempo no ponto" em Voo › 0 Planejar (mapa, minha posição ou área do planejamento; vento a 10, 80 e 120 m, rajada, chuva, visibilidade, nuvens baixas, temperatura e Kp, hora a hora, comparados com o limite do modelo; dados Open-Meteo e NOAA, precisa de internet); classificação no Exército citando a CONDOP nº 02/2024 (Port 454-COTER) e a EB70-N-13.001, com o peso de decolagem de cada modelo; links para os manuais oficiais DJI em Normas; "Seus dados e avisos" no Início: salvar tudo numa pasta (Chrome e Edge gravam direto; nos outros, baixa um .zip), com Missões por data e nome e Avaliações FRVI por instruendo, abrir dados salvos e apagar os dados do aparelho (com janela de confirmação e opção de salvar antes); planejamento do mapa, Reconhecimento do local e Material passam a ficar salvos no aparelho Modelo DJI Mavic 3E (Enterprise) no lugar do Mavic 3 Pro, conferido com o manual v1.4 (RC Pro Enterprise, DJI Pilot 2, LEDs, bateria, vínculo, firmware, mapas offline); textos que valem para os três modelos citam o app de voo (DJI Fly ou DJI Pilot 2); nova aba Aprender › Simulador (DJI Simulator para celular, com controle RC-N2 ou RC-N3, e vídeos oficiais da DJI); a seção Instrutor passa a se chamar Instrução; Seus dados e avisos com lembrete de apagar os dados do aparelho e sobre metadados de fotos e vídeos. Checklist BVLOS abre ao tocar no título; Condições de voo no local (antes Previsão do tempo no ponto): resultado do voo (recomendado, com restrições, não recomendado), vento de 10 a 120 m (30, 60 e 90 m estimados), rajada estimada em altura, umidade, 6 h anteriores e aviso de volta contra o vento. Nova organização: Início · Instrução (Fundamentos, Aeronave, Espaço aéreo, Meteorologia, Normas, Treinamento) · Voo (0 Planejar com Missão, Área de voo, Condições do tempo e BVLOS; 1 FGR; 2 Check list; 3 Panes; 4 Registros com Relatório, Registro de panes e Caderneta) · Avaliação (área do instrutor: fichas FRVI); Alturas reúne a altura AGL e a régua de alturas dos obstáculos; Glossário pela Busca; Dados e segurança da informação com botões no topo e data da última cópia. Voo › 4.4 Manutenção da aeronave (registro por aeronave, tempo de voo tirado da caderneta, planilha CSV); Caderneta com validades do operador (aviso no Início), última manutenção por aeronave e aviso de bateria sem uso há mais de 3 meses; foto do controle RC Pro Enterprise com os botões numerados. Avaliação (FRVI) com “O que observar no instruendo” em cada manobra e nota pela legenda; régua de alturas dos obstáculos aberta. Atalhos do Início na ordem das abas; subabas em formato de botão; vídeos nos cartões Instrução, Voo (N da bússola em vermelho) e Avaliação do Início; Card meteorológico com o mesmo ícone do app; mapa das Condições de voo no local com satélite, satélite com nomes, ruas e relevo; “Usar a área do planejamento” funciona também com a área salva, sem abrir o mapa do planejamento; botão “Gerar previsão no centro (+)” no mapa da previsão; Planejamento com a opção Satélite com nomes e campo para digitar coordenadas (graus decimais, GMS, UTM e MGRS); Condições de voo no local com Imprimir / salvar PDF (1 folha A4).; Imprimir a missão: escolha os itens e gere um PDF só, com dois modelos (Antes de sair: planejamento, condições do tempo e FGR, com check list e conduta em pane opcionais em papel; Fechamento da missão: relatório geral) e a situação de cada item; Dados e segurança da informação com a regra da folha impressa. |
| 1.2 | 02/11/2026 | Tela de Início; abas em três seções (Voo, Aprender, Instrutor) com barra embaixo no celular; novas abas Conhecimentos gerais, Teoria de voo, Tráfego aéreo e Glossário; quadro AirSense (ADS-B); régua de alturas e figuras com fotos e animação; controle DJI RC e drone em foto real; FRZ de aeródromo e heliponto (ICA 100-40 de 2026) com avião e helicóptero animados; sinais luminosos da torre; espaços condicionados; quadro da EB70-N-13.001 (Port 333-COTER/2023); prazos do SARPAS e legislação atualizados para a ICA 100-40 de 2026; legendas das fotos em caixa escura |
| 1.1 | 31/10/2026 | Fotos ilustrativas nas manobras, setas do trajeto, rotores girando (manobras e régua), pinos do controle animados nas manobras de filmagem, novos ícones do pedido de voo, fichas da FRVI por instruendo com cópia de segurança |
| 1.0 | 30/10/2026 | Primeira versão publicada com identificação de autoria e condições de uso |

## Contato

Sugestões, erros e dúvidas sobre o app: pelo botão em Início › Sobre, no próprio app. Dúvidas sobre norma ou autorização de voo: consulte o seu instrutor ou a cadeia de comando.
