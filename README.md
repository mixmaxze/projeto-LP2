# Psquiza

Sistema de gerenciamento de pesquisas acadêmicas desenvolvido como projeto da disciplina de Laboratório de Programação 2.

## Descrição

Psquiza é uma aplicação que permite o cadastro e gerenciamento completo de pesquisas acadêmicas, incluindo o controle de pesquisadores, atividades, problemas e objetivos associados. O sistema oferece funcionalidades para organizar, associar e acompanhar todas as entidades envolvidas em projetos de pesquisa, além de possibilitar a geração de relatórios e resultados.

## Objetivo

Facilitar a gestão de pesquisas acadêmicas através de um sistema centralizado que permite:

- Cadastrar e gerenciar pesquisas com seus respectivos campos de interesse
- Registrar pesquisadores com diferentes perfis (alunos, professores e externos)
- Associar problemas, objetivos e atividades às pesquisas
- Acompanhar a execução de atividades e seus itens
- Gerar resumos e relatórios de resultados
- Persistir dados do sistema
- Realizar buscas por palavras-chave

## Stack e Tecnologias

- Java SE 8
- JUnit 5 (testes unitários)
- EasyAccept (testes de aceitação)
- Serialização Java (persistência de dados)

## Pré-requisitos

- JDK 8 ou superior
- Eclipse IDE (opcional, mas recomendado)

## Instalação

1. Clone o repositório:
```bash
git clone https://github.com/mixmaxze/projeto-LP2.git
cd projeto-LP2
```

2. Se estiver usando Eclipse:
   - Importe o projeto como "Existing Projects into Workspace"
   - O projeto já contém as configurações necessárias (`.project` e `.classpath`)

3. Se estiver usando linha de comando:
   - Compile os arquivos fonte:
```bash
javac -d bin -cp libs/easyaccept.jar src/*/*.java
```

## Uso

### Executando os testes de aceitação

O sistema utiliza o framework EasyAccept para testes de aceitação. Para executar:

```bash
java -cp bin:libs/easyaccept.jar sistema.PsquizaRun
```

Ou execute a classe `sistema.PsquizaRun` através da IDE.

### Executando testes unitários

Os testes unitários estão localizados no pacote `testes_de_unidade` e podem ser executados através do JUnit 5.

### Utilizando o sistema

O sistema é acessado através da classe `Facade`, que expõe todas as funcionalidades disponíveis:

```java
Facade sistema = new Facade();

// Cadastrar uma pesquisa
String codigoPesquisa = sistema.cadastraPesquisa(
    "Homofobia em mensagens online", 
    "computacao, homofobia"
);

// Cadastrar um pesquisador
sistema.cadastraPesquisador(
    "João Silva", 
    "professor", 
    "Doutor em Ciência da Computação",
    "joao@exemplo.com",
    "https://foto.com/joao.jpg"
);

// Associar pesquisador à pesquisa
sistema.associaPesquisador(codigoPesquisa, "joao@exemplo.com");
```

## Estrutura do Projeto

```
projeto-LP2/
├── src/
│   ├── atividades/          # Gerenciamento de atividades e itens
│   │   ├── Atividade.java
│   │   ├── Item.java
│   │   ├── ControladorAtividade.java
│   │   └── ...
│   ├── objetivo/            # Gerenciamento de objetivos
│   │   ├── Objetivo.java
│   │   └── ObjetivoController.java
│   ├── pesquisa/            # Gerenciamento de pesquisas
│   │   ├── Pesquisa.java
│   │   └── PesquisaController.java
│   ├── pesquisador/         # Gerenciamento de pesquisadores
│   │   ├── Pesquisador.java
│   │   ├── Aluno.java
│   │   ├── Professor.java
│   │   └── PesquisadorController.java
│   ├── problema/            # Gerenciamento de problemas
│   │   ├── Problema.java
│   │   └── ProblemaController.java
│   ├── sistema/             # Núcleo do sistema
│   │   ├── Facade.java
│   │   ├── PsquizaRun.java
│   │   ├── BuscadorPalavra.java
│   │   ├── SalvaSistema.java
│   │   └── Verificador.java
│   └── testes_de_unidade/   # Testes unitários
├── easyaccept/              # Casos de teste de aceitação
├── libs/                    # Bibliotecas externas
│   └── easyaccept.jar
├── saves/                   # Arquivos de persistência
├── doc/                     # Documentação Javadoc
└── diagrama_classes/        # Diagramas UML
```

## Funcionalidades Principais

### Pesquisas
- Cadastro, alteração, ativação e encerramento de pesquisas
- Listagem e busca de pesquisas
- Geração de resumos e resultados

### Pesquisadores
- Cadastro de pesquisadores com diferentes perfis (aluno, professor, externo)
- Cadastro de especialidades específicas por tipo
- Ativação e desativação de pesquisadores
- Associação de pesquisadores a pesquisas

### Atividades
- Cadastro de atividades com níveis de risco
- Gerenciamento de itens pendentes e realizados
- Execução de atividades com controle de duração
- Cadastro e listagem de resultados
- Definição de atividades subsequentes

### Problemas e Objetivos
- Cadastro de problemas com viabilidade
- Cadastro de objetivos (gerais ou específicos) com aderência e viabilidade
- Associação de problemas e objetivos a pesquisas

### Busca
- Sistema de busca por palavras-chave em diferentes entidades
- Contagem e listagem de resultados

### Persistência
- Salvamento e carregamento de dados através de serialização
