# Getting Started

This comprehensive guide will help you get up and running with GitHubDemoRepo, whether you're a beginner learning Go or an experienced developer exploring the project.

## 🎯 Prerequisites

### System Requirements
- **Operating System**: Windows, macOS, or Linux
- **Go Version**: Go 1.21 or later
- **Git**: For cloning and version control
- **Terminal/Command Prompt**: For running commands

### Installing Go
If you don't have Go installed:

#### macOS (using Homebrew)
```bash
brew install go
```

#### Windows
1. Download from [golang.org](https://golang.org/downloads/)
2. Run the installer
3. Add Go to your PATH

#### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install golang-go
```

### Verify Installation
```bash
go version
```
Expected output: `go version go1.21.x ...`

## 🚀 Quick Start (5 Minutes)

### 1. Clone the Repository
```bash
git clone https://github.com/MattBabbage/GitHubDemoRepo.git
cd GitHubDemoRepo
```

### 2. Run the Application
```bash
go run main.go
```

### 3. Expected Output
```
hello world
See you later!
```

🎉 **Congratulations!** You've successfully run your first Go program!

## 📚 Detailed Setup Guide

### Understanding the Project Structure
Before diving deeper, familiarize yourself with the project:

```
GitHubDemoRepo/
├── go.mod              # Go module definition
├── main.go             # Application entry point
└── README.blah         # Comprehensive documentation
```

### Go Module Explained
The `go.mod` file defines this as a Go module:
```go
module GitHubDemoRepo

go 1.21
```

This tells Go:
- The module name is `GitHubDemoRepo`
- It requires Go version 1.21 or later
- No external dependencies are needed

### Main Application Code
The `main.go` file contains:
```go
package main

import "fmt"

func main() {
    fmt.Println("hello world")
    fmt.Println("See you later!")
}
```

**Code Breakdown:**
- `package main` - Declares this as an executable program
- `import "fmt"` - Imports the format package for printing
- `func main()` - The entry point of the program
- `fmt.Println()` - Prints text followed by a newline

## 🔧 Development Workflow

### Building the Application
Create an executable binary:
```bash
go build
```

This creates a `GitHubDemoRepo` executable (or `GitHubDemoRepo.exe` on Windows).

### Running the Built Binary
```bash
./GitHubDemoRepo        # On macOS/Linux
.\GitHubDemoRepo.exe    # On Windows
```

### Cleaning Build Artifacts
```bash
go clean
```

## 🧪 Exploring Further

### Modify the Code
Try editing `main.go` to add your own messages:
```go
package main

import "fmt"

func main() {
    fmt.Println("hello world")
    fmt.Println("Welcome to Go programming!")
    fmt.Println("This is my modification!")
    fmt.Println("See you later!")
}
```

### Understanding Go Commands

#### `go run`
- Compiles and runs the program in one step
- Good for development and testing
- Doesn't create a permanent executable

#### `go build`
- Compiles the program into an executable
- Good for distribution
- Creates a binary you can run multiple times

#### `go mod tidy`
- Cleans up the module dependencies
- Removes unused dependencies
- Adds missing dependencies

## 📖 Learning Resources

### Next Steps for Go Learning
1. **Official Go Tour**: [tour.golang.org](https://tour.golang.org)
2. **Go Documentation**: [golang.org/doc](https://golang.org/doc)
3. **Effective Go**: [golang.org/doc/effective_go](https://golang.org/doc/effective_go)

### Recommended Learning Path
1. **Variables and Types** - Learn Go's type system
2. **Functions** - Understand function declaration and usage
3. **Packages** - Organize code into reusable packages
4. **Error Handling** - Go's unique approach to error handling
5. **Concurrency** - Goroutines and channels

## 🛠️ Development Environment Setup

### Recommended IDE/Editors
- **VS Code** with Go extension
- **GoLand** by JetBrains
- **Vim/Neovim** with go.vim
- **Emacs** with go-mode

### Essential VS Code Extensions
```
Go (by Google)
Go Test Explorer
GitLens
GitHub Pull Requests
```

### Useful Go Tools
```bash
go install golang.org/x/tools/cmd/goimports@latest
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
go install golang.org/x/tools/gopls@latest
```

## 🐛 Troubleshooting

### Common Issues

#### "go: command not found"
- **Solution**: Go is not installed or not in your PATH
- **Fix**: Install Go and add it to your system PATH

#### "cannot find module"
- **Solution**: Run from the correct directory
- **Fix**: Ensure you're in the GitHubDemoRepo directory

#### Permission denied (Unix/Linux)
```bash
chmod +x GitHubDemoRepo
./GitHubDemoRepo
```

### Getting Help
1. **Check Go Documentation**: `go help [command]`
2. **Community Forums**: [Go Forum](https://forum.golangbridge.org)
3. **Stack Overflow**: Tag questions with `go`
4. **GitHub Issues**: Report bugs or ask questions

## 🚀 What's Next?

### Experiment and Learn
- Modify the existing code
- Add new functions
- Import additional packages
- Try building web servers or CLI tools

### Explore MattBabbage's Other Projects
- **GoShowcaseAPI** - Advanced Go API patterns
- **goRestAPI** - Test-driven development in Go
- **Clean-Microservice-Showcase** - Microservice architecture

### Contribute
- Fork the repository
- Make improvements
- Submit pull requests
- Share your learning experience

---
*Happy coding! This simple project is your gateway to the powerful world of Go programming.* 🎉