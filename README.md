# Desafio-Proteja-Suas-Senhas
Este repositório contém o write-up detalhado do desafio “Proteja Suas Senhas”, incluindo coleta de informações, análise de vazamentos, identificação de credenciais comprometidas e obtenção da flag final.

Sobre o Desafio

Esse conjunto de atividades pertence a um desafio de CTF (Capture The Flag) focado em OSINT (Open Source Intelligence) e análise de vazamento de dados.
O objetivo é mostrar como informações públicas ou mal protegidas podem ser utilizadas para comprometer contas de colaboradores.

Estrutura do Desafio
Etapa	Tipo de Tarefa	Habilidade Avaliada
1. Identificando colaboradores	Navegação e leitura do site	OSINT, enumeração
2. Mapeando e-mails	Extração de informações visíveis	Reconhecimento
3. Padrão de e-mails	Inferência lógica	Engenharia social, raciocínio
4. Buscando credenciais vazadas	Análise de vazamento de dados	Threat Intelligence, uso de Pastebin
5. Reutilização de senhas	Teste de credenciais no webmail	Post-exploração simulada

Ferramentas e Técnicas Utilizadas

Navegador web

OSINT e enumeração de informações públicas

Análise de padrões em e-mails corporativos

Leitura e interpretação de dumps de vazamento (Pastebin)

Teste controlado de credenciais em webmail

Busca de flags em sistemas comprometidos

Objetivo Didático

Este desafio ensina:

Como dados públicos podem ser usados contra uma empresa.

A importância de usar senhas diferentes em cada serviço.

Por que credenciais vazadas devem ser tratadas com urgência.

A relevância do monitoramento contínuo de vazamentos.

Como equipes de segurança pensam na prática durante investigações.

Write-up das Etapas
1. Identificando Colaboradores 

Foi necessário navegar pelo site do Ficticious Bank e listar líderes e colaboradores.

Líderes

Alice Bernardes — Co-Founder

Gabriel Pereira — Co-Founder

José Fernandes — CEO e Co-Founder

Lívia Rocha — Co-Founder

Colaboradores

Alex Silva — Consultor — alex.silva@ficticiousbank.com

Alessandra Melo — Consultora — alessandra.melo@ficticiousbank.com

Alessandra Figueiredo — Consultora — alessandra.figueiredo@ficticiousbank.com

Bruna Baptista — Consultora — bruna.baptista@ficticiousbank.com

Luiz Peixoto — Consultor — luiz.peixoto@ficticiousbank.com

Manuela Conceição — Consultora — manuela.conceicao@ficticiousbank.com

Martin Dias — Consultor — martin.dias@ficticiousbank.com

Total encontrado: 11 colaboradores

2. Mapeando E-mails 

E-mail da colaboradora Alessandra Melo:
alessandra.melo@ficticiousbank.com

3. Padrão de E-mails (50 pts)

Com base no padrão nome.sobrenome@ficticiousbank.com:

E-mail do CEO José Fernandes:
jose.fernandes@ficticiousbank.com

4. Buscando Credenciais Vazadas 

Após analisar o arquivo publicado pelo grupo P3PP4 H4CK3RS, foi identificada uma credencial de colaborador vazada:

martin.dias@ficticiousbank.com

E-mail alternativo: m.dias@hmail.com

Senha vazada: kRzM36SU9e

5. Reutilização de Senhas (50 pts)

A senha encontrada foi testada no webmail do banco:

Login bem-sucedido em: https://webmail.ficticiousbank.com

Credenciais usadas:

Usuário: martin.dias@ficticiousbank.com
Senha:   kRzM36SU9e


A flag estava na caixa de entrada.

🏁 Flag Final:
GoHacking{ProtejaSuasSenhas!}


Lições Aprendidas

Nunca reutilizar senhas.

Implementar MFA obrigatório.

Monitorar continuamente vazamentos.

Treinar colaboradores sobre segurança digital.

Evitar exposição desnecessária de dados em sites públicos.
