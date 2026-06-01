# 🛠️ Gerador de Script .bat com Menu

[🌐 **Acesse o Gerador Online Agora!**](https://rubenbruno89.github.io/gerador-bat-menu/)

Uma ferramenta web simples, rápida e eficiente para criar scripts em lote (`.bat`) do Windows com um menu interativo numerado. Ideal para administradores de sistema, técnicos de TI e entusiastas que desejam automatizar tarefas sem precisar escrever a lógica do menu do zero.

---

## ✨ Funcionalidades

- ➕ **Adição Dinâmica**: Adicione quantos comandos desejar ao menu.
- ✏️ **Edição em Tempo Real**: Edite o título e o comando diretamente na tabela antes de gerar.
- 🛡️ **Escape Automático**: Caracteres especiais do Windows (`|`, `&`, `<`, `>`, `%`) são escapados automaticamente para evitar erros de sintaxe no script.
- 📋 **Copiar ou Baixar**: Copie o código gerado para a área de transferência ou baixe diretamente o arquivo `.bat` pronto para uso.
- 🎨 **Interface Limpa**: Design moderno com tema escuro, responsivo e sem dependências de frameworks externos.
- ⚡ **100% Client-Side**: Tudo roda no seu navegador. Nenhum dado é enviado para servidores externos.

---

## 🚀 Como Usar

1. Acesse a ferramenta: [https://rubenbruno89.github.io/gerador-bat-menu/](https://rubenbruno89.github.io/gerador-bat-menu/)
2. No campo **Título**, digite o nome que aparecerá no menu (ex: `Limpar Cache DNS`).
3. No campo **Comando**, digite o comando do Windows correspondente (ex: `ipconfig /flushdns`).
4. Clique em **➕ Adicionar**. Repita o processo para quantos itens desejar.
5. Clique em **🔄 Gerar Script** para visualizar o código.
6. Use **💾 Baixar .bat** para salvar o arquivo no seu computador.
7. ⚠️ **Importante**: Clique com o botão direito no arquivo `.bat` baixado e selecione **"Executar como administrador"** para garantir que todos os comandos tenham as permissões necessárias.

---

## 💡 Exemplo de Uso

| Título | Comando |
| :--- | :--- |
| Limpar Cache DNS | `ipconfig /flushdns` |
| Listar Processos | `tasklist` |
| Ver Perfis Wi-Fi | `netsh wlan show profiles` |
| Verificar Integridade do Sistema | `sfc /scannow` |

**Resultado no Menu Gerado:**
```text
==========================================
     MENU DE COMANDOS DO WINDOWS
==========================================

 [1] Limpar Cache DNS
 [2] Listar Processos
 [3] Ver Perfis Wi-Fi
 [4] Verificar Integridade do Sistema
 [0] Sair

==========================================
 Escolha uma opcao:
