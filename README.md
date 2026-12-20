# Auditoria de autenticação em laboratório com Kali Linux e Medusa

> **Projeto de estudo — documentação técnica de laboratório controlado.**
>
> **Transparência:** este material apresenta o planejamento, a metodologia, comandos de referência, análise de riscos e recomendações de defesa. Os testes descritos **não foram executados** neste projeto e, portanto, não são apresentados resultados, capturas de tela ou acessos bem-sucedidos fictícios. A execução prática poderá ser acrescentada posteriormente em um ambiente isolado e autorizado.

## 1. Visão geral

Este projeto estuda como tentativas automatizadas de autenticação podem afetar serviços de rede e aplicações web. O foco é compreender o funcionamento de ataques de força bruta e password spraying, reconhecer sinais de exposição e propor controles preventivos.

O laboratório proposto utiliza duas máquinas virtuais:

- **Kali Linux:** estação de auditoria, com ferramentas de reconhecimento e teste.
- **Metasploitable 2:** máquina intencionalmente vulnerável, destinada exclusivamente a treinamento.

A rede deve permanecer isolada (por exemplo, *Host-only* ou *Internal Network* no VirtualBox), sem encaminhamento de portas para a internet e sem testar sistemas de terceiros.

## 2. Objetivos

- Compreender a diferença entre força bruta e password spraying.
- Conhecer o uso da ferramenta Medusa em serviços de autenticação.
- Identificar serviços expostos em um laboratório controlado.
- Analisar riscos em FTP, formulários web e SMB.
- Relacionar evidências e comportamentos observáveis a medidas de prevenção.
- Registrar o processo de forma clara e reproduzível.

## 3. Ferramentas e ambiente proposto

| Componente | Finalidade |
|---|---|
| VirtualBox | Virtualização das máquinas de laboratório |
| Kali Linux | Ambiente de auditoria |
| Metasploitable 2 | Alvo vulnerável intencional para treinamento |
| Medusa | Auditoria automatizada de autenticação |
| Nmap | Descoberta de hosts e serviços |
| DVWA | Aplicação web deliberadamente vulnerável, quando disponível no ambiente |

### Topologia

```text
        Rede virtual isolada (Host-only / Internal)
                   |
          -------------------
          |                 |
       Kali Linux       Metasploitable 2
       Auditoria        Alvo de laboratório
       Nmap/Medusa      FTP / SMB / DVWA*
```

`*` A disponibilidade do DVWA depende da instalação/configuração presente na imagem utilizada.

### Cuidados de configuração

1. Criar as duas VMs no VirtualBox.
2. Conectá-las à mesma rede virtual isolada.
3. Não utilizar modo Bridge para este exercício.
4. Não configurar redirecionamento de portas do roteador.
5. Usar somente contas e senhas fictícias criadas para o laboratório.
6. Desligar as VMs ao terminar.

## 4. Conceitos fundamentais

### Força bruta

Consiste em testar várias combinações de senhas para uma conta. O risco aumenta quando o serviço permite tentativas ilimitadas, aceita senhas fracas ou não monitora falhas consecutivas.

### Password spraying

Consiste em testar uma senha ou um pequeno conjunto de senhas contra várias contas. Diferentemente da força bruta tradicional, a estratégia tenta reduzir a quantidade de falhas por conta e pode explorar senhas comuns reutilizadas por usuários.

### Enumeração

É a coleta de informações sobre hosts, serviços, usuários ou recursos disponíveis. A enumeração pode ajudar a identificar a superfície de ataque e deve ser limitada a sistemas autorizados.

## 5. Cenário A — FTP

**Objetivo:** estudar o risco de autenticação por senha em um serviço FTP de laboratório.

**Etapas propostas:**

1. Identificar o endereço IP da VM de treinamento.
2. Verificar conectividade entre as VMs.
3. Identificar se a porta FTP está aberta.
4. Confirmar que a conta de teste é fictícia e autorizada.
5. Usar uma lista pequena de senhas fictícias e observar as respostas do serviço.
6. Registrar as tentativas, mensagens de falha e eventuais bloqueios.

**Comandos de reconhecimento (referência):**

```bash
ip addr
ping -c 3 <IP_DA_VM_DE_TREINAMENTO>
nmap -sV -p 21 <IP_DA_VM_DE_TREINAMENTO>
```

**Modelo de comando Medusa (somente no laboratório autorizado):**

```bash
medusa -h <IP_DA_VM_DE_TREINAMENTO> -u <USUARIO_DE_TESTE> \
-P wordlists/exemplo-laboratorio.txt -M ftp -t 2
```

O comando é um modelo: confirmar a disponibilidade e os parâmetros do módulo FTP na versão instalada (`medusa -d` e `medusa -M ftp -q`). Não substituir o endereço por um host público.

**O que documentar:** serviço identificado, conta fictícia usada, tamanho da lista, quantidade de tentativas observadas, resposta do serviço e existência ou ausência de limitação/bloqueio. Não registrar senhas reais.

## 6. Cenário B — formulário web / DVWA

**Objetivo:** entender como formulários de login podem ser expostos a tentativas automatizadas e quais controles reduzem o risco.

**Etapas propostas:**

1. Confirmar que o DVWA está instalado e acessível apenas pela rede isolada.
2. Configurar o nível de segurança da aplicação para o exercício, registrando a configuração.
3. Criar/usar somente credenciais fictícias do laboratório.
4. Observar a resposta de login inválido e os mecanismos de proteção.
5. Avaliar se há atraso, limitação de tentativas, bloqueio temporário, CAPTCHA ou registro de eventos.

**Reconhecimento:**

```bash
nmap -sV -p 80,443 <IP_DA_VM_DE_TREINAMENTO>
```

O envio automatizado em formulários web depende dos parâmetros específicos do formulário (método HTTP, campos, token anti-CSRF e texto de falha). Por isso, não existe um comando universal seguro que funcione em toda instalação do DVWA. A integração deve ser validada com a documentação do módulo disponível na versão instalada do Medusa e com a estrutura do formulário local.

**O que documentar:** URL interna do laboratório, nível de segurança do DVWA, campos envolvidos (sem credenciais), resposta a login inválido e controles observados. Não afirmar que o Medusa autenticou com sucesso sem evidência real.

## 7. Cenário C — SMB e password spraying

**Objetivo:** estudar a exposição do serviço SMB e a diferença entre testar várias senhas em uma conta e testar uma senha de laboratório em várias contas fictícias.

**Reconhecimento:**

```bash
nmap -sV -p 139,445 <IP_DA_VM_DE_TREINAMENTO>
```

**Modelo de password spraying com Medusa:**

```bash
medusa -h <IP_DA_VM_DE_TREINAMENTO> -U <USUARIOS_FICTICIOS.txt> \
-p <SENHA_DE_TESTE> -M smbnt -t 1
```

O nome e os parâmetros do módulo SMB podem variar conforme a compilação. Verificar os módulos disponíveis com `medusa -d` e a ajuda específica antes de qualquer execução. O exemplo é apenas para contas fictícias no laboratório isolado.

**O que documentar:** porta/serviço identificado, quantidade de usuários fictícios, política de senha, comportamento após falhas e evidência de monitoramento. Não enumerar usuários de organizações ou serviços reais.

## 8. Lista de palavras de exemplo

O arquivo `wordlists/exemplo-laboratorio.txt` contém apenas valores fictícios e fracos para demonstrar o conceito em laboratório. Não é uma lista de senhas reais nem deve ser usada contra serviços públicos.

## 9. Análise de riscos e medidas de prevenção

| Risco observado | Medida recomendada |
|---|---|
| Senhas curtas ou previsíveis | Política de senhas longas e únicas; gerenciador de senhas |
| Tentativas ilimitadas | Rate limiting e bloqueio temporário progressivo |
| Reutilização de senhas | MFA e orientação contra reutilização |
| Serviço desnecessariamente exposto | Desabilitar serviços não utilizados e restringir acesso por firewall |
| Falta de visibilidade | Logs centralizados, alertas e monitoramento de falhas |
| SMB exposto a redes não confiáveis | Restringir portas 139/445 e aplicar configuração segura |
| FTP sem proteção adequada | Preferir SFTP/FTPS e evitar credenciais em texto claro |
| Contas privilegiadas vulneráveis | Contas separadas, menor privilégio e MFA |

## 10. Evidências e resultados

**Estado deste envio:** documentação e plano de testes preparados; ambiente virtual e testes práticos não foram executados nesta entrega.

Para completar a validação prática futuramente, incluir nesta seção:
- Captura da topologia das VMs e da configuração de rede isolada.
- Saída do reconhecimento Nmap, ocultando dados que não devam ser divulgados.
- Registro das tentativas no serviço de laboratório.
- Evidência de logs/bloqueio, se existente.
- Análise do resultado e limitações encontradas.

Não inserir prints simulados ou resultados presumidos.

## 11. Conclusão

O estudo demonstra por que serviços de autenticação precisam de controles contra tentativas repetidas e por que a exposição de serviços deve ser reduzida ao mínimo. A força bruta e o password spraying exploram principalmente senhas fracas, reutilizadas ou ausência de limitação e monitoramento. A combinação de MFA, senhas fortes e únicas, restrição de serviços, rate limiting e análise de logs reduz significativamente a superfície de risco.

A principal lição é que ferramentas de auditoria devem ser utilizadas com autorização, escopo definido e ambiente controlado. A documentação transparente dos procedimentos, resultados e limitações faz parte de uma prática responsável de cibersegurança.

## 12. Aviso de uso autorizado

Este projeto tem finalidade educacional. Qualquer teste com Medusa, Nmap ou ferramentas semelhantes deve ocorrer somente em sistemas próprios, em laboratório isolado ou mediante autorização explícita do responsável pelo ambiente. É proibido utilizar os exemplos deste repositório contra contas, redes, sites ou servidores de terceiros.

## 13. Referências

- Kali Linux — https://www.kali.org/
- Medusa — http://www.foofus.net/jmk/medusa/medusa.html
- Nmap Reference Guide — https://nmap.org/book/
- Damn Vulnerable Web Application (DVWA) — http://www.dvwa.co.uk/
- GitHub Docs — https://docs.github.com/pt
- GitHub Markdown — https://docs.github.com/pt/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax
- Material de apoio DIO — https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf

---
**Autoria:** Projeto individual de estudos — Bootcamp de Cibersegurança  
**Tema:** Auditoria de autenticação com Kali Linux e Medusa
