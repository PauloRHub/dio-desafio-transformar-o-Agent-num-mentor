# Fundamentos de Segurança da Informação

Guia conceitual de referência para análise defensiva e validação de falhas em ambientes de estudo controlados.

## Vulnerabilidade

Uma vulnerabilidade é uma falha em um sistema, aplicação ou processo que pode permitir comportamentos indesejados ou comprometer a segurança.

## Ameaça

Uma ameaça representa qualquer agente, evento ou ação capaz de explorar uma vulnerabilidade.

## Risco

Risco é a combinação entre:

- **probabilidade:** chance de a vulnerabilidade ser explorada no contexto atual;
- **impacto:** dano técnico ou operacional caso a exploração ocorra.

## Princípios de segurança (Tríade CIA)

### Confidencialidade

Garantir que apenas pessoas e processos autorizados tenham acesso às informações.

### Integridade

Garantir que dados e configurações não sejam alterados ou corrompidos indevidamente.

### Disponibilidade

Garantir que sistemas, dados e serviços continuem acessíveis quando necessários.

## Boas práticas

- manter sistemas, dependências e serviços atualizados;
- utilizar autenticação forte (como MFA e senhas seguras);
- aplicar o princípio do menor privilégio;
- monitorar eventos e registrar logs relevantes;
- realizar backups regulares e testados;
- corrigir vulnerabilidades conhecidas com base em padrões (CVE/CWE);
- isolar ambientes de estudo e testes práticos (usando `127.0.0.1` / `localhost` em containers ou redes isoladas em VMs, sem expor alvos vulneráveis na rede externa).
