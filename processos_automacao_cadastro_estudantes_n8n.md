# Automação de cadastro de estudantes — n8n

## Objetivo
Receber respostas do Google Forms, validar o e-mail do estudante, registrar os cadastros válidos no Google Sheets e enviar uma confirmação pelo Gmail.

## Aplicações
- **Google Forms:** coleta os dados do estudante.
- **Google Sheets:** armazena as respostas e os cadastros aprovados.
- **n8n:** executa a automação.
- **Gmail:** envia a confirmação de cadastro.

## Campos sugeridos no formulário
| Campo | Tipo |
|---|---|
| Nome completo | Texto |
| E-mail | Texto |
| Telefone | Texto |
| Curso | Lista suspensa |

Vincule o Google Forms a uma planilha de respostas.

## Nós do workflow

### 1. Google Sheets Trigger
- **Função:** detectar a chegada de uma nova resposta.
- **Configuração:** selecionar a planilha vinculada ao Forms e o evento de nova linha (Row Added, conforme a versão do node).
- **Saída:** dados enviados pelo estudante.

### 2. IF — validar e-mail
Crie uma condição booleana usando a expressão abaixo (ajuste `E-mail` para o nome exato da coluna):

```javascript
{{ /^[^\\s@]+@[^\\s@]+\\.[^\\s@]+$/.test(($json["E-mail"] || "").trim()) }}
```

- **TRUE:** o e-mail está preenchido e tem formato básico válido.
- **FALSE:** e-mail ausente ou com formato inválido; não conectar a ações de cadastro ou envio.

> A expressão valida apenas o formato. Ela não confirma que a caixa postal existe ou que pode receber mensagens.

### 3. Google Sheets — Append Row
Conecte à saída **TRUE** do IF.
- **Função:** inserir uma nova linha na planilha oficial de estudantes.
- **Operação:** Append Row (ou equivalente na versão instalada).
- **Mapeamento sugerido:**
  - Nome ← `Nome completo`
  - E-mail ← `E-mail`
  - Telefone ← `Telefone`
  - Curso ← `Curso`
  - Data do cadastro ← data/hora da resposta, se disponível

### 4. Gmail — Send Message
Conecte após o Google Sheets.
- **To:** e-mail recebido do formulário.
- **Subject:** `Confirmação de cadastro – Curso de Automação`
- **Body:** mensagem de confirmação, incluindo o nome do estudante.

Exemplo de mensagem:

> Olá, {{nome}}!
>
> Confirmamos o recebimento do seu cadastro no Curso de Automação. Seus dados foram registrados com sucesso.
>
> Agradecemos pelo interesse e desejamos sucesso em sua jornada de aprendizagem!
>
> Atenciosamente,  
> Equipe do Curso de Automação

Substitua `{{nome}}` pelo campo dinâmico correspondente do formulário.

## Lógica do workflow

```text
Google Forms
    |
Google Sheets Trigger (nova resposta)
    |
IF (e-mail preenchido e formato válido?)
    | TRUE                         | FALSE
    v                              v
Google Sheets — Append Row       Ignorar registro
    |                            Não salvar
Gmail — Send Message             Não enviar e-mail
    |
Fim
```

## Regras de funcionamento
| Condição | Salvar na planilha oficial? | Enviar confirmação? |
|---|---:|---:|
| E-mail válido | Sim | Sim |
| E-mail vazio | Não | Não |
| E-mail em formato inválido | Não | Não |

## Organização recomendada das planilhas
Mantenha separadas:
1. **Respostas do Forms:** aba/planilha original preenchida pelo Google Forms e monitorada pelo Trigger.
2. **Cadastro de estudantes:** aba/planilha de destino alimentada pelo node Append Row.

Essa separação evita que a inserção do cadastro aprovado seja confundida com uma nova resposta do formulário e dispare o gatilho novamente.

## Testes antes de ativar
1. Enviar uma resposta com e-mail válido: deve registrar e enviar confirmação.
2. Enviar uma resposta sem e-mail: deve seguir pela saída FALSE e não registrar nem enviar.
3. Enviar uma resposta com formato inválido: deve seguir pela saída FALSE.
4. Confirmar se os campos estão mapeados corretamente.
5. Verificar a execução e o resultado do Gmail.

## Observações
- Configure as credenciais OAuth do Google para Sheets e Gmail no n8n.
- O nome dos eventos e operações pode variar conforme a versão do n8n.
- Para evitar cadastros duplicados, pode-se acrescentar futuramente uma consulta pelo e-mail antes do Append Row.
- A validação por expressão regular não comprova a existência real do endereço de e-mail.
