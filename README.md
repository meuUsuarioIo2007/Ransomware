# Ransomware de Bloqueio de Tela (Screen Locker) - Educacional

## ⚠️ Aviso Ético e Legal ⚠️

Este projeto foi criado **estritamente para fins educacionais** e de pesquisa em segurança da informação. Ele demonstra como um ransomware do tipo "bloqueador de tela" e mecanismos de persistência funcionam.

**NÃO EXECUTE ESTE SCRIPT EM MÁQUINAS SEM CONSENTIMENTO EXPLÍCITO.** O uso indevido desta ferramenta é ilegal e pode causar problemas reais. O autor não se responsabiliza por qualquer uso malicioso ou dano causado por este projeto.

---

## Sobre o Projeto

Este é um ransomware do tipo **Screen Locker** escrito em Python. Diferente de ransomwares que criptografam arquivos, este apenas bloqueia o acesso à área de trabalho do usuário, exibindo uma tela em tela cheia que não pode ser facilmente fechada.

O objetivo é estudar e entender duas técnicas comuns em malwares:

1.  **Bloqueio de Interface do Usuário:** Como um programa pode sobrepor todas as outras janelas e impedir o uso do sistema.
2.  **Persistência:** Como o malware garante que será executado novamente mesmo que o computador seja reiniciado.

### Como Funciona?

*   **`main.py`**: O script principal que inicia o ataque.
*   **`pywebview`**: A biblioteca usada para criar uma janela de navegador em tela cheia, sem bordas e sempre no topo.
*   **`ransom_screen.html`**: A página HTML que é exibida na tela de bloqueio. É aqui que a "mensagem de resgate" é mostrada.
*   **Persistência**: O script se copia para o registro do Windows (`Software\Microsoft\Windows\CurrentVersion\Run`) sob o nome `SystemSecurityService`. Isso faz com que o ransomware seja iniciado automaticamente toda vez que o usuário faz login.
*   **Desativação**: A página HTML pode chamar uma função Python (`api.shutdown()`) se a chave correta for inserida, que remove a entrada do registro e fecha a aplicação.

---

## Como Testar (Ambiente Seguro)

**Recomendação:** Use uma Máquina Virtual (VM) para qualquer teste.

### 1. Instalar Dependências

```bash
# Instale a biblioteca para a interface web
pip install pywebview

# Se for compilar um .exe, instale o PyInstaller
pip install pyinstaller
```

### 2. Executar o Script

Para testar o bloqueio de tela sem ativar a persistência, simplesmente execute:

```bash
python main.py
```

> **Nota:** Neste modo, o script não será adicionado à inicialização. Fechar o terminal ou a janela principal (se possível) encerrará o programa.

### 3. Compilar e Testar a Persistência

Para simular um ataque real onde o malware persiste após a reinicialização, você pode compilá-lo em um executável.

```bash
# O arquivo .spec já está configurado
pyinstaller teste_ransom.spec
```

Após a compilação, execute o arquivo encontrado na pasta `dist/main/main.exe`. Ele irá bloquear a tela e se adicionar à inicialização do Windows.

---

## Como Desativar e Remover o Ransomware

Se você executou o teste de persistência, siga estes passos para remover o bloqueio:

### Método 1: Chave de Desativação (se souber)

A forma mais simples é inserir a "chave de resgate" correta na tela de bloqueio, que irá acionar a função de autodesligamento e limpeza.

### Método 2: Remoção Manual (Modo de Segurança)

Se a chave não funcionar ou não for conhecida, este é o método garantido:

1.  **Reinicie o computador em Modo de Segurança**.
    *   Pressione `Win + R`, digite `msconfig` e tecle Enter.
    *   Vá para a aba **Inicialização do Sistema**.
    *   Marque a opção **Inicialização segura** e clique em OK.
    *   Reinicie o computador.

2.  **Abra o Editor de Registro**.
    *   No Modo de Segurança, pressione `Win + R`, digite `regedit` e tecle Enter.

3.  **Remova a Chave de Persistência**.
    *   Navegue até o seguinte caminho:
        `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`
    *   No painel direito, encontre e **delete** a entrada chamada `SystemSecurityService`.

4.  **Desative o Modo de Segurança**.
    *   Abra o `msconfig` novamente (como no passo 1).
    *   Desmarque a opção **Inicialização segura** e reinicie o computador.

O computador será iniciado normalmente, sem o bloqueador de tela.
#
BY LAURINDO ABEL AFONSO
#
