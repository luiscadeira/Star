# STAR STUDIO CAR

Aplicação web para gerenciar a agenda, orçamentos, serviços e histórico da STAR STUDIO CAR.

## Demonstração

**Acesse o sistema publicado:** [https://luiscadeira.github.io/Star/](https://luiscadeira.github.io/Star/)

## Imagens do sistema

### Agenda

![Agenda semanal](agenda.jpg)

### Orçamentos e agendamentos

![Cadastro de orçamentos e agendamentos](adicionar-serviços.jpg)

### Histórico

![Histórico de serviços](historico.jpg)

### Configuração de serviços

![Gerenciamento de serviços](serviços.jpg)

## Funcionalidades

### Agenda

- Consulta da agenda semanal.
- Configuracao dos dias como aberta, reservado ou confirmar.
- Compartilhamento da agenda pelo WhatsApp.
- Exportacao do agendamento no formato ICS.

### Orcamentos

- Cadastro do cliente.
- Cadastro separado de veículo e placa.
- Busca do cliente pelo histórico usando a placa.
- Seleção dos serviços disponíveis.
- Serviços favoritos aparecem primeiro.
- Resumo separado para orçamento e agendamento.
- Envio direto da mensagem pelo WhatsApp.
- Exportacao para arquivo ICS e Google Agenda.
- Valores diferentes para pagamento normal e Pix.
- Valores de orçamento editáveis individualmente.
- Geracao de mensagens formatadas para WhatsApp.
- Tipos de mensagem:
  - Orçamento.
  - Confirmacao de agendamento.

### Mensagens

As mensagens incluem:

- Nome do cliente.
- Veiculo e placa.
- Data e horário.
- Serviços contratados.
- Valor total.
- Parcelamento no cartão.
- Valor no Pix.
- Vistoria, quando selecionada.
- Localização da empresa.

### Historico

- Registro automático dos agendamentos.
- Pesquisa por cliente, veículo ou placa.
- Marcação de agendamentos como concluídos.
- Informacoes de cliente, veículo, placa, data, hora e valor.
- Envio de mensagem de veículo pronto.
- Exclusao de itens individuais ou limpeza completa.

### Configuracoes

- Adicao de novos serviços.
- Edicao do nome, ícone, valor normal e valor Pix.
- Exclusao de serviços.
- Restauracao do catálogo padrão.
- Salvamento no navegador e sincronizacao com o servidor.

## Catalogo atual

| Serviço | Valor | Pix |
|---|---:|---:|
| Lavagem Comercial - P | R$ 65,00 | R$ 60,00 |
| Lavagem Comercial - M | R$ 70,00 | R$ 65,00 |
| Lavagem Comercial - G | R$ 80,00 | R$ 75,00 |
| Lavagem Detalhada | R$ 219,00 | R$ 189,00 |
| Higienizacao de Banco | R$ 219,00 | R$ 189,00 |
| Higienizacao Interna | R$ 329,00 | R$ 299,00 |
| Polimento c/ Enceramento | R$ 399,00 | R$ 369,00 |
| Polimento c/ Enceramento - G | R$ 489,00 | R$ 449,00 |
| Higienizacao + Polimento | R$ 699,00 | R$ 639,00 |

Os dados podem ser editados na aba `CONFIG`.

## Tecnologias

- HTML5.
- CSS3.
- JavaScript puro.
- LocalStorage.
- PHP para persistencia dos serviços.
- JSON.
- Progressive Web App.
- WhatsApp.

## Estrutura

```text
index.html            Interface e regras da aplicacao
styles.css            Estilos principais
pwa-styles.css        Estilos da interface PWA
manifest.json         Configuracao do aplicativo
sw.js                 Service Worker
services.json         Catalogo de serviços
save_services.php     Persistencia dos serviços no servidor
README.md             Documentacao do projeto
```

## Executando localmente

O projeto pode ser executado em uma instalação WAMP:

```text
C:\wamp64\www\starstudio\Orçamento
```

No navegador:

```text
http://localhost/starstudio/Orçamento/
```

## Persistencia

Os dados principais sao armazenados no LocalStorage do navegador. O catalogo de serviços também pode ser sincronizado com `services.json` por meio de `save_services.php`.
