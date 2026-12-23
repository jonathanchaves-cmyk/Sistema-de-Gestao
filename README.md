# Sistema para distribuidoras

Referência funcional [DistribuiPro](https://www.distribuipro.com.br/). Arquitetura proposta a partir da página pública. Use marca, textos e dados fictícios próprios.

## Primeiro dia

1. Crie docs/escopo.md. Defina quem vende, separa, entrega e cancela. Comece com unidades inteiras, reserva na confirmação, baixa na expedição e liberação no cancelamento anterior à expedição.
2. Confira git --version, node --version e npm.cmd --version. Instale Node.js LTS com npm se necessário. Para os serviços locais, prepare Docker com Compose na semana 4.
3. Crie um repositório privado vazio no GitHub. Troque SEU-USUARIO e ajuste o nome. No PowerShell na pasta arquitetura, execute

~~~powershell
git init -b main
git add README.md PROGRESSO.md .gitignore docs/escopo.md
git diff --cached
git commit -m "docs: registrar plano e escopo"
git remote add origin https://github.com/SEU-USUARIO/arquitetura.git
git push -u origin main
git switch -c feat/site-inicial
New-Item -ItemType Directory -Force apps
npx.cmd create-next-app@latest apps/site --use-npm
Set-Location apps/site
npm.cmd run dev
~~~

Escolha TypeScript, ESLint e App Router. Abra http://localhost:3000. Edite app/page.tsx ou src/app/page.tsx. Adicione título, texto e botão para demonstração. Confira a atualização e pare com Ctrl+C.

~~~powershell
npm.cmd run lint
npm.cmd run build
Set-Location ../..
git status --short
# Atualize o diário antes de adicionar os arquivos
git add apps/site PROGRESSO.md
git diff --cached --stat
git commit -m "feat(site): criar pagina inicial"
git push -u origin feat/site-inicial
~~~

Confira o conteúdo enviado, incluindo package-lock.json e excluindo segredos. Abra Pull Request com objetivo, teste e resultado. Após integrar, use git switch main, git pull --ff-only e git switch -c feat/simulador. Repita o ciclo para cada tarefa, ajustando caminho e branch. Se incompleta, deixe a solicitação como rascunho e continue na mesma branch.

## Cronograma para piloto

Estimativa de 20 horas semanais para uma pessoa experiente. Reestime a cada duas semanas.

| Semana | Construir | Teste de aceite |
|---|---|---|
| 1 | Escopo, GitHub, site e automação de lint e build | Clonar em outra pasta, rodar npm.cmd ci e build em apps/site |
| 2 | Menu, demonstração, recursos, segmentos, comparativo, simulador, planos e dúvidas | Celular e teclado. 60 × 6 × 0,5 × 26 ÷ 60 = 78 horas. Zero pedidos dá zero |
| 3 | Painel, login gerenciado, empresas e perfis | Empresa B não lê dados da A. Motorista não altera preços |
| 4 | API de produtos, preços e clientes | Recarregar cadastro e rejeitar código repetido na empresa |
| 5 | Lotes, validade, saldo e reservas | Entrar 10, reservar 3, exibir 7 disponíveis. Priorizar lote válido que vence primeiro |
| 6 | Rascunho, itens e totais em centavos no servidor | 2 × R$ 12,50 = R$ 25. Preservar preço histórico |
| 7 | Confirmar e cancelar | Duas compras disputam a última unidade. Só uma confirma. Cancelar libera saldo uma vez |
| 8 | Separação, expedição e entrega manual no histórico | Expedir 3 deixa 7 físicas e zero reservadas. Registrar responsável e data de entrega |
| 9 | Fila, entregas, motoristas e rotas. Migrar histórico e conferir totais | Desligar entregas, expedir, religar e conferir uma tarefa por pedido |
| 10 | PDV, descontos, registro de pagamento, troco e recibo | Receber 30 por venda de 25, devolver 5. Clique duplo não duplica baixa |
| 11 | Faturamento por cliente, período e produto | Excluir cancelamentos e evitar contagem dupla entre PDV e pedidos |
| 12 | Alertas de validade, estoque e painel | Testar datas limite e reprocessar sem duplicar avisos |
| 13 | Cadastro de empresa pelo site e configuração inicial | Criar empresa de teste, entrar e cadastrar produto |
| 14 | Homologação independente, métricas e recuperação | Atualizar só estoque, reverter versão e restaurar backup isolado |
| 15 | Falhas, concorrência, carga, privacidade e acessibilidade | Conferir pedidos e saldos após recuperação |
| 16 | Piloto, treinamento e correções | Operador conclui fluxo sozinho e gerente confere fechamento |

Cobrança recorrente, processamento bancário, emissão fiscal e otimização automática de rotas exigem escopo próprio. Registrar Pix não comprova liquidação.

## Organização e testes

Crie apps/site e apps/painel com Next.js. Em services crie cadastros, estoque, vendas (inclui PDV), entregas, relatorios e avisos com NestJS. Cada um tem dependências, testes, versão, publicação e banco PostgreSQL próprios. Use contracts para OpenAPI e eventos versionados e infra para Compose. Valide identidade, empresa e permissão em cada API.

Para cada tarefa, escreva entrada e resultado esperado, faça tela com dados fictícios incluindo erro e carregamento, defina contrato, migração e regra de negócio, teste API isolada e conecte a tela. Automatize cálculos com testes unitários, banco com testes de integração e jornadas com Playwright.

Em .github/workflows filtre por pasta. Mudanças em contratos disparam testes dos consumidores. Execute npm ci, lint, testes e build. Após integração publique site estático e contêineres independentes identificados pelo commit em homologação. Teste antes de promover a mesma versão. Mantenha segredos no provedor, HTTPS e bancos separados por ambiente. Adicione campos antes de remover antigos para permitir voltar à versão anterior.

## Ensaios de falha em homologação

- Site estático e simulador local continuam sem o ERP. Painel carrega cada seção separadamente com tempo limite e opção de tentar novamente.
- Estoque fora do ar permite consulta de pedidos e rascunhos. Bloqueie confirmação, PDV e expedição. Grave pedido pendente com chave única. Reserve em transação no estoque pela mesma chave. Se perder a resposta consulte a reserva antes de repetir. Reconcilie pendências e libere reservas expiradas. Converta reserva em baixa uma só vez.
- Grave evento e alteração juntos no banco local (outbox). Publique depois no RabbitMQ. Consumidores gravam identificador e alteração juntos para ignorar duplicatas. Limite tentativas e separe falhas persistentes para revisão.
- Desligue relatórios e faça venda. Mostre indicador indisponível ou última atualização. Religue e confira totais. Pare a fila e verifique se eventos acumulados são processados ao retornar.
- Na pasta do Compose use docker compose stop estoque e depois docker compose start estoque. Registre IDs e saldos antes e depois. Monitore erros, latência e idade da fila. Planeje redundância dos bancos e fila, réplicas e testes de restauração.

## Retomada

Preencha PROGRESSO.md, confira git status e git diff, adicione só arquivos da tarefa, faça commit, push e confira o GitHub. No dia seguinte execute

~~~powershell
git status -sb
git branch --show-current
git log -5 --oneline
Get-Content -Encoding UTF8 PROGRESSO.md
~~~

Na branch certa, limpa e com remoto configurado, use git pull --ff-only. Em outro computador clone o projeto, selecione a branch com git switch e recrie configurações locais a partir de .env.example. Na pasta da aplicação rode npm.cmd ci se necessário e npm.cmd run dev. Repita o último teste antes de avançar.
