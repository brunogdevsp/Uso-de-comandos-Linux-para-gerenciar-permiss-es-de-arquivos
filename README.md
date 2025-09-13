🔐 Gerenciamento de Permissões de Arquivos no Linux
Este repositório documenta uma atividade prática realizada como parte do curso de Cibersegurança oferecido pelo Google, em parceria com a Coursera e o CIEE (Centro de Integração Empresa-Escola).

📚 Objetivo
Demonstrar o uso de comandos Linux para gerenciar permissões de arquivos e diretórios, uma habilidade essencial para profissionais que atuam com infraestrutura, DevOps e segurança da informação.

🛠️ Comandos Utilizados
Durante a prática, foram explorados comandos essenciais para controle de acesso:

Comando	Função
ls -l	Lista arquivos com detalhes de permissões, proprietário e grupo
chmod	Altera permissões de leitura, escrita e execução
chown	Modifica o proprietário e grupo de um arquivo ou diretório
umask	Define permissões padrão para novos arquivos
📁 Exemplos de Código
1. Ver permissões de arquivos
bash
ls -l arquivo.txt
Saída típica:

Código
-rw-r--r-- 1 bruno usuarios 1024 set 12 22:00 arquivo.txt

2. Alterar permissões (leitura, escrita e execução)
bash
chmod 755 script.sh
Permissões resultantes:

Código
-rwxr-xr-x

3. Alterar proprietário e grupo
bash
sudo chown bruno:admin relatorio.pdf


▶️ Instruções de Execução
Pré-requisitos:
Sistema Linux ou WSL (Windows Subsystem for Linux)

Terminal Bash

Permissões de administrador (para sudo)

Passo a passo:
Abra o terminal

Navegue até o diretório do projeto

bash
cd ~/projetos/permissoes-linux
Liste os arquivos e verifique permissões

bash
ls -l
Modifique permissões conforme necessário

bash
chmod 644 dados.txt
Altere proprietário se necessário

bash
sudo chown usuario:grupo dados.txt
🎓 Mini Tutorial: Entendendo Permissões
Estrutura de permissões:
Código
-rwxr-xr--
r = read (leitura)

w = write (escrita)

x = execute (execução)

Dividido em três blocos:

Usuário (owner) → rwx

Grupo (group) → r-x

Outros (others) → r--

Permissões numéricas:
Permissão	Valor
Nenhuma	0
Execução	1
Escrita	2
Leitura	4
Exemplo: chmod 754 → rwxr-xr--

💼 Aplicação no Mercado de Trabalho
Saber configurar permissões corretamente é essencial para garantir:

Confidencialidade: proteger dados sensíveis

Integridade: evitar alterações indevidas

Disponibilidade: garantir acesso seguro e contínuo

Erros simples podem abrir brechas para ataques, vazamentos ou comprometimento de sistemas. Por isso, dominar o ambiente Linux e aplicar boas práticas é um diferencial competitivo.

🤝 Agradecimentos
Agradeço às instituições envolvidas por proporcionarem uma formação tão alinhada com as demandas reais do setor de tecnologia:

Google Career Certificates

Coursera

CIEE – Centro de Integração Empresa-Escola

📌 Licença
Este projeto é apenas demonstrativo e educacional. Sinta-se livre para usar, adaptar e compartilhar com os devidos créditos.
