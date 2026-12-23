# Aula 01 · Git e GitHub no Windows

**Ponto de retomada — prática ainda não iniciada.** Comece na seção 1. A documentação foi enviada pelo navegador. A cópia local ainda precisa ser ligada ao histórico remoto. Reserve de 20 a 40 minutos.

## 1. Onde estou trabalhando?

No Explorador de Arquivos, abra Documentos → arquitetura. Clique na barra de endereço, digite powershell e pressione Enter. Execute uma linha por vez.

~~~powershell
Get-Location
Get-ChildItem -Force
git --version
git status
~~~

O primeiro comando mostra a pasta atual. Se o caminho não terminar em arquitetura, volte ao Explorador e abra o terminal na pasta correta. O segundo inclui itens ocultos. Confira README.md, PROGRESSO.md e .gitignore. O terceiro mostra a versão instalada do Git.

**Como interpretar o último comando** — Se aparecer “not a git repository”, a pasta ainda não tem histórico local. É o resultado esperado nesta primeira prática. Se aparecer uma branch, confira a raiz com git rev-parse --show-toplevel e as conexões com git remote -v antes de prosseguir. Não inicialize de novo.

## 2. O que acontece quando salvamos?

O Git registra versões no computador e funciona offline. O GitHub hospeda uma cópia remota que permite colaborar, revisar mudanças e automatizar testes. Fazer upload pelo navegador altera só a cópia remota.

| Operação | Efeito |
|---|---|
| Editar | Muda a cópia de trabalho |
| git add | Seleciona o conteúdo atual para o próximo registro |
| git commit | Registra localmente a seleção com autor e mensagem |
| git push | Envia commits ao remoto |
| git fetch | Busca o histórico sem alterar os arquivos de trabalho |
| git pull | Busca e integra alterações na branch atual |
| git log | Exibe o histórico |

Uma branch é uma linha de desenvolvimento. Usaremos main como versão de referência e uma branch por tarefa. Pense no simulador do site. Você pode testar a fórmula em feat/simulador, revisar os testes e só então integrar a alteração à main.

## 3. Quem assina os commits?

~~~powershell
git config --get user.name
git config --get user.email
~~~

Se os dados já estiverem corretos, mantenha-os. Se quiser um padrão para todos os projetos desse usuário do Windows, substitua os exemplos abaixo. Em computador compartilhado ou com identidades diferentes, prefira configurar apenas este projeto após a inicialização da seção 4, trocando --global por --local.

~~~powershell
git config --global user.name "Seu nome"
git config --global user.email "Seu endereço noreply do GitHub"
~~~

Copie seu endereço noreply das [configurações de e-mail](https://github.com/settings/emails). Repita as consultas para conferir. A autoria fica no histórico público. A autenticação para enviar alterações é uma etapa separada. Não publique tokens, senhas ou dados pessoais nas capturas.

## 4. Conectar uma pasta que já contém arquivos

Em um computador novo, git clone baixa o histórico e cria uma cópia de trabalho em uma pasta nova. Aqui já temos arquivos locais e commits remotos. Vamos inspecionar os dois lados antes de integrar as versões. Ignore as instruções de criar um repositório vazio no README para este exercício.

Somente se a pasta ainda não for um repositório, execute

~~~powershell
git init -b main
Get-ChildItem -Force
~~~

A pasta oculta .git guarda histórico e configurações. A opção -b define o nome da primeira branch. Se o Windows não conseguir criar .git, pare e guarde a mensagem de erro. Não desative as proteções do sistema.

~~~powershell
git remote -v
~~~

Se não houver origin, cadastre o endereço abaixo. Se já existir, confira o endereço e pule o cadastro. Se for outro projeto, pare para revisar.

~~~powershell
git remote add origin https://github.com/jonathanchaves-cmyk/Sistema-de-Gestao.git
git remote -v
~~~

Origin é o apelido local do endereço. As linhas fetch e push mostram os destinos configurados para leitura e envio. Para verificar a leitura, execute

~~~powershell
git fetch origin
git log origin/main --oneline -5
git ls-tree -r --name-only origin/main
git status -sb
~~~

Origin/main representa a última versão da main conhecida após a busca. Procure a documentação inicial (8e67fbb) e a aula mais recente. A listagem remota deve incluir README.md, PROGRESSO.md, .gitignore e AULA-01.md. A aula pode ainda não aparecer no Explorador. Isso é esperado porque fetch preserva os arquivos locais.

## 5. Diagnóstico do ambiente

~~~powershell
node --version
npm.cmd --version
code --version
winget --version
docker --version
docker compose version
~~~

Node executa JavaScript, npm gerencia dependências, code abre o VS Code e winget instala ferramentas do Windows. Docker isola serviços e Compose inicia vários deles juntos. Um comando desconhecido pode indicar instalação ausente ou programa fora do PATH, a lista de pastas pesquisadas pelo terminal. Anote cada resultado antes de instalar qualquer coisa.

## 6. Revisão com o professor

- [ ] Conferi o diretório e os três arquivos locais.
- [ ] Verifiquei a identidade do Git sem expor o e-mail.
- [ ] Confirmei a URL de origin e consultei o histórico remoto.
- [ ] Listei as ferramentas disponíveis e os erros.
- [ ] Consigo explicar por que fetch não atualizou o diário local.

Pare aqui antes de commit, pull, push ou reset. Na próxima etapa, vamos comparar os arquivos, preservar alterações locais e associar main a origin/main. Depois vamos preparar o editor, Node e npm e testar a primeira aplicação.

**Para retomar em outra conversa**, diga “Estou na Aula 01 do Sistema-de-Gestao. Leia PROGRESSO.md e AULA-01.md no GitHub. Quero executar cada passo e entender o resultado antes de avançar.” Inclua o último comando executado e o resultado sem credenciais.

[Voltar ao diário](PROGRESSO.md)
