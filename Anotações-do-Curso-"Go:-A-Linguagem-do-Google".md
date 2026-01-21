[Curso da Alura](https://cursos.alura.com.br/course/golang
)

## 📚 **Introdução ao Go**

### **O que é Go?**
- **Nome alternativo**: Golang
- **Criador**: Google (2009)
- **Propósito**: Linguagem moderna para resolver problemas de compilação lenta do C/C++
- **Características principais**: Simplicidade, rapidez e eficiência

### **Por que o Google criou Go?**
- A maioria dos projetos Google usava C/C++
- Processo de compilação era **muito lento** e complicado
- Necessidade de uma linguagem **moderna, rápida e simples**
- Solução: Go = performance do C + simplicidade moderna

---

## 🚀 **Características Principais do Go**

### **Compilação**
- ⚡ **Compilação extremamente rápida**
- 🔄 Processo de build otimizado
- 📦 Gera binários independentes (não precisa de runtime)

### **Sintaxe e Design**
- 🎯 **Apenas 25 palavras-chave** (vs Java ~50, C++ ~95)
- 📏 **Sintaxe minimalista e consistente**
- 🚫 **Zero tolerância a código não utilizado** (variáveis, imports)
- ⚖️ **Convenções rígidas** (formatação automática com `gofmt`)

### **Modularização e Pacotes**
- 📚 **Sistema de pacotes poderoso**
- 🔗 **Importação simples e eficiente**
- 🌐 **Gestão de dependências moderna** (Go Modules)

### **Concorrência**
- 🔀 **Goroutines**: threads leves e eficientes
- 📡 **Channels**: comunicação segura entre goroutines
- ⚡ **Paralelismo nativo** e fácil de usar

---

## 🛠️ **Ambiente de Desenvolvimento**

### **Instalação e Verificação**
```bash
# Verificar versão instalada
go version

# Site oficial
https://go.dev/
```

### **Estrutura de Projeto (Tradicional GOPATH)**
```
~/go/
├── bin/    # Binários compilados
├── pkg/    # Pacotes/dependências
└── src/    # Código fonte
```

### **Estrutura Moderna (Go Modules)**
```
projeto/
├── go.mod      # Definição do módulo
├── go.sum      # Checksums das dependências
├── main.go     # Arquivo principal
└── ...         # Outros arquivos
```

### **Ferramentas de Desenvolvimento**
- **Editor recomendado**: VS Code + Go Extension
- **Autocompletar e debugging** integrados
- **Formatação automática** com `gofmt`

---

## 💻 **Comandos Essenciais**

### **Execução e Compilação**
```bash
# Compilar + executar diretamente
go run main.go

# Compilar apenas (gera binário)
go build main.go
go build -o nome_customizado main.go

# Executar binário compilado
./main
./nome_customizado

# Instalar como ferramenta global
go install
```

### **Importante sobre Desenvolvimento**
- 🔄 **go run**: Compila + executa automaticamente (ideal para desenvolvimento)
- ⚙️ **go build**: Só compila (ideal para produção)
- 📝 **Mudanças no código**: Precisa recompilar o binário manualmente

---

## 📝 **Sintaxe e Convenções**

### **Regras Básicas**
```go
// ❌ Não precisa de ponto e vírgula
fmt.Println("Hello, World!")

// ✅ Chaves na mesma linha (obrigatório)
func main() {
    // código aqui
}

// ❌ Isso gerará erro de compilação:
func main() 
{
    // código aqui
}
```

### **Case Sensitivity**
```go
// Go diferencia maiúsculas e minúsculas
var nome string    // variável privada
var Nome string    // variável pública (exportada)
```

---

## 🔢 **Variáveis e Tipos**

### **Declaração de Variáveis**
```go
// Forma completa
var nome string = "Luana"

// Inferência de tipo
var nome = "Luana"

// Declaração curta (apenas dentro de funções)
nome := "Luana"

// Múltiplas variáveis
var nome, idade = "Luana", 25
nome, idade := "Luana", 25
```

### **Tipos Numéricos**
```go
// ❌ Não existe apenas "float"
// ✅ Tipos específicos
var preco float32 = 19.99
var salario float64 = 5000.50

var idade int = 25
var populacao int64 = 1000000
```

### **Descobrindo Tipos**
```go
import "reflect"

nome := "Luana"
fmt.Println(reflect.TypeOf(nome)) // string
```

---

## 🎮 **Entrada e Saída**

### **Leitura de Input**
```go
// Leitura formatada
var comando int
fmt.Scanf("%d", &comando)

// Leitura simples (recomendada)
var comando int
fmt.Scan(&comando)

// Leitura de string com espaços
reader := bufio.NewReader(os.Stdin)
texto, _ := reader.ReadString('
')
```

### **Saída de Programa**
```go
// Sucesso
os.Exit(0)

// Erro
os.Exit(-1)  // ou qualquer número != 0
```

---

## 🔄 **Estruturas de Controle**

### **Condicionais**
```go
// If simples (sem parênteses)
if comando == 1 {
    fmt.Println("Opção 1")
}

// If-else if-else
if comando == 1 {
    // código
} else if comando == 2 {
    // código
} else {
    // código
}
```

### **Switch**
```go
// Switch sem break (automático)
switch comando {
case 1:
    fmt.Println("Opção 1")
case 2:
    fmt.Println("Opção 2")
default:
    fmt.Println("Opção inválida")
}
```

### **Loops**
```go
// ❌ Não existe while em Go
// ✅ Apenas for com diferentes formas

// For tradicional
for i := 0; i < 10; i++ {
    fmt.Println(i)
}

// For como while
for condition {
    // código
}

// Loop infinito
for {
    // código
    if shouldBreak {
        break
    }
}

// Range (arrays, slices, maps)
for index, value := range slice {
    fmt.Printf("Index: %d, Value: %s
", index, value)
}
```

---

## 📊 **Arrays e Slices**

### **Arrays (tamanho fixo)**
```go
// Declaração com tamanho fixo
var sites [4]string
sites[0] = "https://google.com"

// Inicialização direta
sites := [4]string{"site1", "site2", "site3", "site4"}
```

### **Slices (tamanho dinâmico)**
```go
// Slice vazio
var sites []string

// Slice com valores iniciais
sites := []string{"site1", "site2"}

// Adicionar elementos (capacidade cresce automaticamente)
sites = append(sites, "novo_site")

// Slice é uma abstração sobre array
// Quando append precisa, a capacidade DUPLICA automaticamente
```

---

## 🌐 **Comunicação Web**

### **Pacote net/http**
```go
import "net/http"

// Fazendo requisição HTTP
response, err := http.Get("https://www.google.com")
if err != nil {
    fmt.Println("Erro:", err)
    return
}
defer response.Body.Close() // SEMPRE fechar o Body

// Verificar status
if response.StatusCode == 200 {
    fmt.Println("Site online!")
} else {
    fmt.Printf("Problema: Status %d
", response.StatusCode)
}
```

### **Tratamento de Erros**
```go
// Go usa múltiplos retornos para erros
response, err := http.Get(url)
if err != nil {
    // Tratar erro
    fmt.Println("Erro ao acessar:", err)
    return
}
// Continuar com response...
```

### **Site para Testes**
- **httpbin.org**: Útil para testar diferentes status codes
  - `https://httpbin.org/status/200` (sucesso)
  - `https://httpbin.org/status/404` (erro)
  - `https://httpbin.org/status/500` (erro servidor)

---

## 📁 **Manipulação de Arquivos**

### **Lendo Arquivos**
```go
// Abrir arquivo
file, err := os.Open("sites.txt")
if err != nil {
    fmt.Println("Erro ao abrir arquivo:", err)
    return
}
defer file.Close() // SEMPRE fechar arquivo

// Ler linha por linha
reader := bufio.NewReader(file)
for {
    linha, err := reader.ReadString('
')
    if err == io.EOF {
        break // Fim do arquivo
    }
    linha = strings.TrimSpace(linha) // Remover 

    // Processar linha...
}
```

### **Escrevendo Arquivos**
```go
// Abrir arquivo para escrita (cria se não existir)
file, err := os.OpenFile("log.txt", os.O_RDWR|os.O_CREATE|os.O_APPEND, 0666)
if err != nil {
    fmt.Println("Erro:", err)
    return
}
defer file.Close()

// Escrever no arquivo
file.WriteString("Conteúdo do log
")
```

---

## 🏗️ **Boas Práticas**

### **Constantes para Magic Numbers**
```go
// ❌ Evitar magic numbers
for i := 0; i < 3; i++ { ... }

// ✅ Usar constantes
const MONITORINGS = 3
for i := 0; i < MONITORINGS; i++ { ... }
```

### **Gestão de Recursos**
```go
// SEMPRE usar defer para fechar recursos
file, err := os.Open("arquivo.txt")
if err != nil {
    return
}
defer file.Close() // Será executado quando a função terminar

response, err := http.Get(url)
if err != nil {
    return
}
defer response.Body.Close()
```

### **Tratamento de Erros**
```go
// SEMPRE verificar erros
result, err := funcaoQuePodefFalhar()
if err != nil {
    // Tratar erro apropriadamente
    log.Printf("Erro: %v", err)
    return
}
// Usar result...
```

---

## 📋 **Projeto do Curso: Monitor de Sites**

### **Funcionalidades Implementadas**
1. **Menu interativo** com opções numeradas
2. **Monitoramento HTTP** de múltiplos sites
3. **Logging automático** com timestamps
4. **Configuração via arquivo** (sites.txt)
5. **Loop de monitoramento** com delay configurável

### **Tecnologias Utilizadas**
- `net/http` para requisições web
- `bufio` para leitura eficiente de arquivos
- `time` para delays e timestamps
- `os` para manipulação de arquivos e sistema
- `strings` para manipulação de texto

### **Aprendizados Práticos**
- Estruturação de projeto Go
- Modularização em funções
- Tratamento robusto de erros
- Manipulação de arquivos
- Comunicação web com APIs
- Interface de linha de comando

---

## 🎯 **Próximos Passos Sugeridos**

1. **Aprofundar Concorrência**: Goroutines e Channels
2. **Testes Unitários**: Pacote testing
3. **APIs REST**: Frameworks como Gin ou Echo
4. **Banco de Dados**: Drivers SQL e ORMs
5. **Deploy**: Containerização com Docker
6. **Ferramentas**: Go Modules, linting, profiling

---

**Curso concluído com sucesso!** 🎉  
*Projeto criado*: Monitor de Sites em Go  
*Repositório*: https://github.com/luacarol/website-monitoring
