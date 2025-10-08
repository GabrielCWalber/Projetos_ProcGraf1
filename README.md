# Processamento Gráfico: Fundamentos 2025/2

Repositório com os projetos desenvolvidos para a Atividade Acadêmica **Processamento Gráfico: Fundamentos**, parte do curso de graduação em **Ciência da Computação da Unisinos**.

👤 **Nome Completo:** Gabriel Cezar Walber

## 📂 Estrutura do Repositório:

```plaintext
📂 Projetos_ProcGraf1/
├── 📂 include/               # Cabeçalhos e bibliotecas de terceiros
│   └── 📂 glad/              # Cabeçalhos da GLAD (OpenGL Loader)
│       ├── glad.h
│       └── 📂 KHR/           # Diretório com cabeçalhos da Khronos (GLAD)
│           └── khrplatform.h
├── 📂 common/                # Código reutilizável entre os projetos
│   └── glad.c                # Implementação da GLAD
├── 📂 src/                   # Código-fonte dos exemplos e exercícios
│   ├── 📂 Hello/     # Exemplos passados em aula
│   │   │
│   │   ...
│   └── 📂 Execicios/     # Exemplos passados em aula
│       ├── 📂 Lista1/
│       │   ├── 📂 Ex5/
│       │   │   ├── 📂 Ex5a/
│       │   │   │   └── Ex5a.cpp
│       │   │   ├── 📂 Ex5b/
│       │   │   │   └── Ex5b.cpp
│       │   │   ...
│       │   ├── 📂 Ex6/
│       │   │   ├── 📂 Circulo/
│       │   │   │   └── Circulo.cpp
│       │   │   ...
│       │   ├── 📂 Ex7/
│       │   │   └── Ex7.cpp
│       │   ...
│       └── 📂 Lista2/
│           ├── 📂 Ex1/
│           │   └── Ex1.cpp
│           ...
├── 📂 build/                 # Diretório gerado pelo CMake (não incluído no repositório)
├── 📄 CMakeLists.txt         # Configuração do CMake para compilar os projetos
├── 📄 README.md              # Este arquivo, com a documentação do repositório
├── 📄 ...
...
```


## Informações Técnicas

- **Linguagem:** C++ (C++11 ou superior)
- **API Gráfica:** OpenGL 3.3+ (core profile)
- **Dependências:** GLFW, GLAD, stb_image, glm
- **IDE/Compilador:** Visual Studio Code / MinGW / CMake (ou equivalente)
- **Plataforma-alvo:** Windows / Linux / MacOS
