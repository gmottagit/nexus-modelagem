# Nexus

> Bate-papo, transmissões ao vivo e muito mais, em uma única plataforma acadêmica.

Projeto de análise e modelagem desenvolvido na disciplina de **Introdução à Modelagem de Sistemas** (Ciência da Computação, UFRJ).

**[Acesse o protótipo no Figma](https://www.figma.com/design/ZT1JVRD139eCcaAysvT95x/Prototipa%C3%A7%C3%A3o--trabalho-de-IMS?node-id=5-1935&t=KFNFY7GN5lGS1epY-1)**

> Este repositório contém requisitos, modelagem UML e protótipo. O sistema não foi implementado.

## O problema

Alunos e professores alternam entre várias plataformas para conversar, fazer reuniões, publicar materiais e entregar tarefas. Muitas limitam recursos em contas gratuitas, como a duração das videochamadas. O Nexus propõe reunir essas funções em um só ambiente.

## Principais funcionalidades

- Cadastro e login de alunos, professores e monitores
- Turmas e grupos por disciplina ou projeto
- Chat individual e em grupo, com anexos e materiais didáticos
- Transmissões ao vivo sem limite de tempo, com compartilhamento de tela
- Criação, entrega e correção de tarefas, com nota e feedback
- Calendário integrado aos prazos acadêmicos

## Casos de uso

| ID | Caso de uso | Atores |
|----|-------------|--------|
| UC01 | Cadastrar usuário | Aluno, Professor |
| UC02 | Efetuar login | Aluno, Professor, Monitor |
| UC03 | Gerenciar perfil / conta | Aluno, Professor, Monitor |
| UC04 | Gerir turmas e grupos | Professor |
| UC05 | Participar em grupos | Aluno, Professor, Monitor |
| UC06 | Gerenciar participantes | Aluno, Professor, Monitor |
| UC07 | Gerenciar tarefas | Professor, Monitor |
| UC08 | Acessar e entregar tarefa | Aluno |
| UC09 | Avaliar tarefas | Professor, Monitor |
| UC10 | Trocar mensagens e compartilhar materiais | Aluno, Professor, Monitor |
| UC11 | Gerenciar transmissões ao vivo | Aluno, Professor, Monitor |
| UC12 | Gerenciar calendário / agenda | Aluno, Professor, Monitor |

Os fluxos completos estão na [especificação dos casos de uso](docs/especificacao-casos-de-uso.pdf).

## Requisitos não funcionais (destaques)

- **Desempenho:** resposta em até 3 segundos nas funções comuns
- **Capacidade:** 1.500 usuários iniciais e até 100 por videoconferência
- **Segurança:** autenticação, criptografia e conformidade com a LGPD
- **Confiabilidade:** backup diário
- **Portabilidade:** Windows, Linux, macOS, Android, iOS e principais navegadores
- **Acessibilidade:** contraste, filtro de cores e janela de Libras

Detalhes no [documento de visão](docs/documento-de-visao.pdf).

## Diagramas

| Diagrama | O que mostra | Arquivo editável |
|----------|--------------|------------------|
| Casos de uso | Atores e funcionalidades | [casos-de-uso.drawio](diagramas/casos-de-uso.drawio) |
| Classes | Estrutura, atributos e operações | [classes.drawio](diagramas/classes.drawio) |
| Objetos | Exemplo de instâncias em execução | [objetos.drawio](diagramas/objetos.drawio) |
| Pacotes | Organização em módulos | [pacotes.drawio](diagramas/pacotes.drawio) |
| Sequência | Interações na entrega de tarefa | [sequencia.drawio](diagramas/sequencia.drawio) |
| Atividades | Fluxo do UC08 (acessar e entregar tarefa) | [atividades.drawio](diagramas/atividades.drawio) |

Os arquivos `.drawio` podem ser abertos em [app.diagrams.net](https://app.diagrams.net).

<details>
<summary><b>Casos de uso</b></summary>

![Diagrama de casos de uso](diagramas/img/casos-de-uso.png)
</details>

<details>
<summary><b>Classes</b></summary>

![Diagrama de classes](diagramas/img/classes.png)
</details>

<details>
<summary><b>Objetos</b></summary>

![Diagrama de objetos](diagramas/img/objetos.png)
</details>

<details>
<summary><b>Pacotes</b></summary>

![Diagrama de pacotes](diagramas/img/pacotes.png)
</details>

<details>
<summary><b>Sequência</b></summary>

![Diagrama de sequência](diagramas/img/sequencia.png)
</details>

<details>
<summary><b>Atividades</b></summary>

![Diagrama de atividades](diagramas/img/atividades.png)
</details>

## Estrutura do repositório

```
.
├── README.md
├── docs/
│   ├── documento-de-visao.pdf
│   └── especificacao-casos-de-uso.pdf
└── diagramas/
    ├── *.drawio
    └── img/*.png
```

## Fora do escopo

- Jogos integrados ou transmissão nativa de jogos
- Informações gerais da universidade, como transporte e restaurante universitário
- Funções administrativas, como controle de funcionários e gastos

## Equipe

- [@gmottagit](https://github.com/gmottagit)
- [@eduardo783745](https://github.com/eduardo783745)
- [@Max-126](https://github.com/Max-126)
- [@Matheuspm2005](https://github.com/Matheuspm2005)
