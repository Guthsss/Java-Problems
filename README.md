# Java Problems - JetBrains Academy (Hyperskill)

Repositório dedicado ao armazenamento e organização das resoluções de exercícios e desafios práticos desenvolvidos ao longo da trilha de Java na JetBrains Academy (Hyperskill).

O repositório é atualizado continuamente conforme avanço nos módulos e conteúdos do curso, servindo como histórico de estudos e prática com a linguagem.

## Estrutura do Projeto

A organização dos exercícios segue a divisão por tópicos no diretório `Topics/`:

```text
Java Problems/
├── Topics/
│   ├── Adding annotations/
│   ├── Declaring functionality with interfaces/
│   ├── Defining classes/
│   ├── Getters and setters/
│   ├── Inheritance/
│   ├── Instance methods/
│   ├── Keyword  super/
│   ├── Method overriding/
│   ├── Multiple constructors/
│   └── Processing strings/
├── build.gradle
├── course-info.yaml
└── settings.gradle
```

Cada pasta em `Topics` representa um tema específico e contém subdiretórios com os exercícios práticos e arquivos de código-fonte (`.java`).

## Tecnologias e Ferramentas

- Java 11
- Gradle
- IntelliJ IDEA
- Plataforma Hyperskill / JetBrains Academy

## Como Executar

O projeto pode ser aberto diretamente no IntelliJ IDEA com o plugin JetBrains Academy / EduTools, ou gerenciado via Gradle:

- **Compilar o projeto:**
  ```bash
  ./gradlew build
  ```

- **Executar testes dos exercícios:**
  ```bash
  ./gradlew test
  ```
