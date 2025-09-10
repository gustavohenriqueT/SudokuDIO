# 🧩 Sudoku Console Game

Um jogo de **Sudoku** implementado em **Java** para rodar no console.  
Permite iniciar um novo jogo, inserir ou remover números, visualizar o tabuleiro, verificar status e finalizar a partida.

---

## 📌 Funcionalidades
- Iniciar um novo jogo
- Inserir número em uma posição
- Remover número de uma posição
- Visualizar tabuleiro atual
- Verificar status do jogo (concluído, incompleto ou com erros)
- Limpar o jogo
- Finalizar jogo
- Sair do programa

---

## 🚀 Como executar
1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/sudoku-console.g
   
2. Compile o projeto:
    ```bash
   javac -d out src/br/com/dio/*.java src/br/com/dio/model/*.java src/br/com/dio/util/*.java

3. Execute o programa:
    ```bash
   java -cp out br.com.dio.Main

---

## 🛠 Estrutura do projeto
```bash
src/
 └── br/com/dio/
     ├── Main.java          # Classe principal com o menu
     ├── model/
     │    ├── Board.java    # Representa o tabuleiro
     │    └── Space.java    # Representa cada espaço/célula
     └── util/
          └── BoardTemplate.java  # Template para exibir o tabuleiro