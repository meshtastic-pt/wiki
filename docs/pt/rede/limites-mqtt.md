---
title: Limites do servidor MQTT
description: Consulta as quotas do servidor MQTT da Comunidade Meshtastic Portugal, vê quando podes voltar a enviar pacotes e descobre o que fazer se a ligação for recusada.
---

## Em resumo

O servidor MQTT da Comunidade Meshtastic Portugal limita os envios para evitar que um rádio mal configurado ou uma aplicação em ciclo sobrecarreguem o serviço. Cada mensagem de texto, posição ou atualização de bateria enviada ao servidor é um **pacote**.

- **Receber mensagens não consome quota.** As quotas de envio são separadas por tipo de pacote. Podes esgotar a quota de posições e continuar a enviar texto.
- **O servidor descarta os pacotes em excesso.** A aplicação pode continuar a mostrar «ligado» mesmo que um envio tenha sido recusado.
- **Rejeições sucessivas podem bloquear o IP público** de todos os equipamentos que partilham a ligação. Se uma mensagem não chegar, evita reenvios seguidos.
- Estes limites aplicam-se à passagem pelo MQTT. A comunicação local por rádio (RF) pode continuar mesmo com o IP bloqueado.

> **Valores verificados na configuração de produção a 20 de dezembro de 2026.** A Equipa de Curadores pode alterá-los. As quotas indicam os máximos configurados. A entrega depende também das restantes regras do servidor e da ligação à rede.

## Rádio próprio, gateway e origem

O mesmo rádio pode desempenhar dois papéis. Para saberes que limites consultar, identifica quem criou o pacote e quem o enviou ao servidor.

- **Rádio próprio.** O rádio A está ligado ao MQTT e envia a sua própria posição. Consulta a primeira tabela.
- **Encaminhamento por gateway.** O rádio A transmite a posição por LoRa. O rádio B recebe-a e envia-a ao servidor. Neste caso, A é a **origem** e B é o **gateway**. Consulta a segunda tabela.

## Quotas por tipo de pacote

### Envios do próprio rádio

| Tipo de pacote | Limite por rádio |
|---|---:|
| Posição (`POSITION_APP`) | 4 / 15 min |
| Telemetria (`TELEMETRY_APP`) | 3 / 15 min |
| Informação do nó (`NODEINFO_APP`) | 20 / 30 min |
| Mensagens de texto (`TEXT_MESSAGE_APP`) | 60 / hora |
| Traçado de rota (`TRACEROUTE_APP`) | 50 / hora |
| Teste de alcance (`RANGE_TEST_APP`) | Bloqueado |
| Tipo não identificado (`UNKNOWN_APP`) | 250 / hora |
| Outros tipos | 30 / 15 min |

### Pacotes encaminhados por um gateway

A quota **por gateway** é partilhada pelos rádios cujos pacotes esse gateway encaminha. A quota **por origem** acompanha o rádio que criou o pacote, somando os envios por todos os gateways. O pacote tem de cumprir todas as regras aplicáveis.

| Tipo de pacote | Por gateway | Por origem |
|---|---:|---:|
| Posição | 4 / 15 min | 8 / 15 min |
| Telemetria | 3 / 15 min | 6 / 15 min |
| Informação do nó | 20 / 30 min | **4 / 12 horas** |
| Mensagens de texto | 60 / hora | 120 / hora |
| Traçado de rota | Sem quota específica | **5 / 30 min** e 100 / hora |
| Teste de alcance | Bloqueado | Bloqueado |
| Tipo não identificado | 200 / hora | 400 / hora |
| Outros tipos | Sem quota específica | 30 / 15 min |

Nos **traçados de rota** (*traceroutes*), a ausência de uma quota específica do gateway faz com que se aplique a regra geral de 5 por 30 minutos por rádio de origem. O limite de 100 por hora também é verificado. Na prática, a regra dos 30 minutos é a mais restritiva.

Em ambas as tabelas, **tipo não identificado** significa que o servidor não conseguiu identificar o conteúdo do pacote, por exemplo, por desconhecer a chave de cifra. **Outros tipos** são pacotes identificados sem regra própria, como `NEIGHBORINFO_APP` e `STORE_FORWARD_APP`.

### Exemplos de encaminhamento

- **Cinco rádios, um gateway.** Em 15 minutos, o gateway encaminha quatro posições de quatro rádios diferentes. A posição do quinto rádio é descartada por esse percurso, mesmo que seja a primeira desse rádio.
- **Um rádio, cinco gateways.** Se os cinco gateways entregarem cópias do mesmo pacote de informação do nó, só uma conta para a quota por origem. Depois de quatro pacotes distintos desse rádio em 12 horas, mudar de gateway não permite enviar um quinto enquanto a quota estiver esgotada.

## Quando volta a haver quota

### Janela deslizante

O servidor conta os envios dentro do período imediatamente anterior. Cada envio deixa de contar individualmente quando sai desse período. A quota não é reposta a horas fixas.

Imagina que um rádio envia a sua própria posição, com um limite de 4 por 15 minutos. Neste exemplo, as restantes regras permitem o envio.

| Hora | Posições já contabilizadas nos 15 minutos anteriores | Resultado |
|---|---:|---|
| 10:00 | 0 | Aceite |
| 10:02 | 1 | Aceite |
| 10:04 | 2 | Aceite |
| 10:06 | 3 | Aceite |
| 10:08 | 4 | Descartada |
| 10:16 | 3 | Aceite |

Às 10:16, a posição das 10:00 já saiu da janela. As posições das 10:02, 10:04 e 10:06 ainda contam. A posição descartada às 10:08 não ficou em espera. A das 10:16 é um novo envio.

### Recuperação gradual por origem

Nos pacotes encaminhados, o servidor também controla o ritmo de envio do rádio de origem. Para os tipos com uma regra específica na primeira tabela, usa esses valores para repor capacidade gradualmente (*token bucket*).

Por exemplo, para 4 posições em 15 minutos, recupera-se capacidade para uma posição a cada **3 minutos e 45 segundos**, até ao máximo de quatro. Mesmo que a origem já tenha recuperado capacidade, o envio pode ser recusado se a quota do gateway continuar esgotada.

Reiniciar o rádio, fechar a aplicação ou voltar a ligar ao servidor não repõe as quotas. Os contadores também se mantêm após um reinício normal do servidor.

## Rajadas de envios

Além das quotas por tipo, há limites para muitos pacotes num intervalo muito curto:

| Proteção | Limite |
|---|---:|
| Pacotes vindos do mesmo IP | 40 por segundo |
| Pacotes no conjunto do servidor | 100 por segundo |

**Todos os equipamentos que usam o mesmo IP público partilham o limite de rajadas desse IP.** Isto pode acontecer com vários rádios e telemóveis ligados à mesma rede Wi-Fi, a uma rede móvel ou a uma VPN.

Esta verificação é feita antes de identificar o tipo de pacote ou de descartar cópias repetidas. Todos os pacotes contam para as rajadas, incluindo repetições e atualizações de estado.

Não existe uma quota por tipo de pacote associada ao IP. A proteção contra rajadas e o bloqueio automático continuam a aplicar-se ao IP.

## O que acontece quando se ultrapassa um limite

O servidor descarta o pacote em excesso sem o guardar para envio posterior. Uma rejeição isolada não bloqueia o IP. Se os envios continuarem, as rejeições podem acumular-se até aos limites abaixo.

### Bloqueio automático do IP

> **O bloqueio de um IP afeta todos os equipamentos que partilham esse endereço público.** O servidor desliga as ligações existentes e recusa novas ligações desse IP enquanto o bloqueio estiver ativo.

| Motivo | Rejeições do mesmo IP que levam ao bloqueio |
|---|---:|
| Quota por tipo de pacote esgotada | 15 em 60 segundos |
| Limite de rajada excedido no IP ou no servidor | 3 em 30 segundos |

O servidor soma as **rejeições** dos equipamentos que partilham o IP, incluindo as de gateways que encaminham pacotes de outros rádios. Por exemplo, se dois gateways no mesmo IP acumularem respetivamente 8 e 7 rejeições por quota em 60 segundos, atingem juntos o limiar de bloqueio.

O intervalo de 5 minutos previsto na configuração evita que o servidor repita a ação de bloqueio em sequência. A duração do bloqueio é definida separadamente.

## Outras restrições do serviço

Mesmo com quota disponível, uma ligação ou mensagem pode ser recusada por outros motivos.

- **Localização do IP.** O servidor só aceita ligações de endereços IP associados a **Portugal ou Espanha**. Conta a localização do IP público, independentemente da posição GPS do rádio. Uma VPN pode alterar essa localização. O servidor também bloqueia algumas redes, geralmente associadas a serviços de VPN ou a tráfego abusivo, como ataques distribuídos de negação de serviço (DDoS).
- **Canais terminados em `_RF`.** O servidor MQTT da Comunidade Meshtastic Portugal recusa mensagens destes canais. A regra distingue maiúsculas de minúsculas. Aplica-se a `Portugal_RF`, mas não a `Portugal_rf`, `Portugal_Rf` ou `RF_Portugal`. Outros brokers podem ter políticas diferentes.
- **Ligações em mensagens de texto.** O servidor descarta mensagens com endereços `http://` ou `https://`, exceto quando todos apontam para `meshtastic.pt` ou para os seus subdomínios. A Equipa de Curadores adotou esta medida em resposta a abusos nos canais públicos, incluindo a partilha de ligações para distribuir malware. A equipa avalia continuamente que outros domínios poderá incluir na lista de domínios permitidos.
- **Bloqueios manuais.** A Equipa de Curadores pode bloquear um IP ou um rádio, ou definir limites diferentes para um rádio específico.

## Se as mensagens deixarem de chegar

**Para de reenviar a mensagem e interrompe os testes em ciclo.** Verifica o que deixou de funcionar antes de tentares novamente.

| O que observas | O que verificar |
|---|---|
| O rádio continua ligado, mas só as posições ou a telemetria deixaram de passar. | Consulta a quota desse tipo de pacote. Reduz a frequência de envio e aguarda que a quota recupere. |
| Só falham mensagens de um canal ou com determinados endereços. | Confirma o sufixo do canal, a opção *Uplink* e os domínios das ligações incluídas no texto. |
| Vários rádios ligados ao mesmo gateway deixaram de aparecer no MQTT. | Verifica o total de envios do gateway e se há aplicações ou rádios a fazer testes repetidos. |
| Todos os equipamentos na mesma ligação à Internet foram desligados e não conseguem voltar a ligar-se. | Verifica a ligação à Internet, a localização do IP público e se há uma VPN ativa. Pode haver um bloqueio do IP. |

### Como saber se o meu nó ou IP está bloqueado?

Na [página de consulta de bloqueios](https://meshtastic.pt/unblock), pesquisa pelo **identificador do nó** ou pelo **endereço IP público** da ligação ao servidor MQTT.

Os bloqueios temporários expiram automaticamente no fim do prazo definido. Se o bloqueio não tiver prazo ou se o problema persistir, **contacta a Equipa de Curadores**. Indica a data e hora aproximadas, o identificador do rádio, o tipo de pacote e, se souberes, o gateway utilizado. Partilha o IP público apenas em privado. Nunca envies palavras-passe nem chaves de canais.

## Boas práticas

- Segue os [Modos de Funcionamento](https://meshtastic.pt/getstarted/modes) para reduzir o risco de atingir os limites. Tem em conta o tráfego dos restantes equipamentos que partilham o teu IP.
- Evita traçados de rota em ciclo e mantém o teste de alcance desligado no MQTT.
- Se manténs um gateway, verifica a frequência das atualizações automáticas dos rádios que ele encaminha. Mesmo que cada rádio envie pouco, a soma pode esgotar a quota do gateway.

## Perguntas frequentes

### Uso MQTT passivo. Os meus pacotes contam?

Sim, se outro rádio os encaminhar para o servidor. Nesse caso, o teu rádio é a origem e o rádio ligado ao MQTT é o gateway. Um eventual bloqueio por esses envios afeta o IP usado pelo gateway.

### Se vários gateways ouvirem o mesmo pacote, ele conta várias vezes?

Para as quotas por tipo, as cópias repetidas são descartadas antes da contagem. Para a proteção contra rajadas, cada cópia que chega ao servidor conta, porque essa verificação ocorre antes da remoção de duplicados.

### Posso continuar a comunicar por rádio se o meu IP for bloqueado?

Sim, desde que exista um percurso por RF até ao destino. O bloqueio impede a ligação desse IP ao servidor MQTT da Comunidade Meshtastic Portugal. Para testar o percurso por rádio ou confirmar a configuração dos canais, consulta o [guia de MQTT](mqtt.md).
