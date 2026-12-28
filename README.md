<p align="center">
  <img src="telas/simbolo.svg" width="72" alt="" />
</p>

<h1 align="center">Psibook</h1>

<p align="center">
  A agenda, as fichas e o fechamento do mês de uma psicóloga num caderno só.<br />
  <a href="https://psibook-app.vercel.app"><strong>psibook-app.vercel.app</strong></a>
</p>

<p align="center">
  <img src="telas/entrada.png" width="860" alt="Entrada do Psibook com a página do dia de um caderno, com o que retomar grifado" />
</p>

<p align="center">
  <img src="telas/hoje.png" width="860" alt="Tela Hoje do Psibook com as sessões do dia, o que retomar com cada pessoa e os números da semana" />
</p>

O Psibook é um sistema de gestão para psicólogas que atendem por conta própria. Entre uma
sessão e outra sobra pouco tempo para lembrar o que retomar com cada pessoa, registrar o que
aconteceu, confirmar o dia seguinte e, no fim do mês, cobrar todo mundo. No Psibook isso fica
no mesmo lugar.

Este repositório é a vitrine do projeto: telas, funcionalidades e como o sistema foi pensado.
O código é privado. O link acima abre uma demonstração sem cadastro, com uma clínica fictícia.

## Do primeiro contato ao recibo

**Hoje.** As sessões do dia, com o que ficou para retomar em cada uma grifado como num
caderno, e o que ainda falta registrar. Os lembretes de amanhã saem prontos para o WhatsApp.

**Agenda da semana.** Online em amarelo, presencial em verde, e os horários livres contornados.
Um toque no horário livre marca a sessão, e a lista de horários vagos vira mensagem para quem
quer remarcar.

<table>
  <tr>
    <td width="74%"><img src="telas/agenda.png" alt="Agenda da semana com sessões online, presenciais e horários livres" /></td>
    <td><img src="telas/celular-agenda.png" alt="Agenda da semana no celular" /></td>
  </tr>
</table>

**Ficha do paciente.** Dados, horários, histórico das sessões e o que foi combinado em cada uma.

<p align="center">
  <img src="telas/ficha.png" width="760" alt="Ficha de um paciente com dados e histórico de sessões" />
</p>

**Registro depois da sessão.** Síntese, combinados e o que retomar na próxima. O rascunho é
salvo enquanto se escreve. A anotação privada tem um campo próprio e nunca entra em mensagens
nem em documentos.

<p align="center">
  <img src="telas/registro.png" width="760" alt="Registro de uma sessão com o campo separado de anotação privada" />
</p>

**Fechamento do mês.** O sistema soma as sessões e as faltas de cada pessoa, escreve a mensagem
de cobrança com a chave Pix e separa os dados do recibo no Receita Saúde.

<p align="center">
  <img src="telas/financeiro.png" width="760" alt="Fechamento do mês com sessões, faltas, total e situação de cada paciente" />
</p>

**Documentos.** Contrato, declaração de comparecimento e outros modelos preenchidos com os
dados da ficha e baixados em PDF.

**Lista de espera.** Quem está aguardando, em que horários pode, e um botão que transforma a
pessoa em paciente quando surge a vaga.

## Privacidade

O **modo discreto** troca todos os nomes por códigos com um clique ou um atalho do teclado,
para quando há alguém por perto da tela.

<p align="center">
  <img src="telas/discreto.png" width="760" alt="Tela Hoje no modo discreto, com códigos no lugar dos nomes" />
</p>

Os dados são cifrados no próprio navegador antes de sair dele. O servidor guarda só o conteúdo
cifrado, e a chave fica no código de acesso, que ele nunca recebe. Com esse código dá para
abrir o mesmo espaço em outro aparelho.

## Modo escuro

<p align="center">
  <img src="telas/escuro.png" width="860" alt="Tela Hoje no modo escuro" />
</p>

## Como foi feito

- React 19 com Next.js
- Tailwind CSS, com componentes do React Bits adaptados à identidade do projeto
- Criptografia no navegador com Web Crypto (AES-GCM)
- Supabase (Postgres), com área e usuário próprios
- Hospedado na Vercel, com servidor e banco em São Paulo

Todas as telas acima usam dados de exemplo.

---

© 2026 Gustavo Fernandes. Todos os direitos reservados.
