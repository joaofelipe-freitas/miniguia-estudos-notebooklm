# Caderno Temático: Computação Quântica e o Futuro da Cibersegurança

Este repositório contém a documentação técnica e o guia de estudos elaborados durante o desafio "Caderno Temático no NotebookLM", proposto pela DIO. O projeto explora o impacto da **computação quântica** nos atuais padrões de criptografia e as estratégias de mitigação em desenvolvimento.

## Contexto e Objetivos

**Tema:** O impacto das tecnologias de computação quântica na segurança da informação e a transição para a **criptografia pós-quântica (PQC)**.

As infraestruturas globais de segurança dependem de algoritmos criptográficos (como **RSA** e **ECC**) cuja força reside na dificuldade de resolver problemas matemáticos complexos, como fatoração de grandes números primos. O desenvolvimento de computadores quânticos viáveis tecnicamente ameaça quebrar esses padrões por meio de algoritmos como o de **Shor**. 

**Objetivos do estudo:**
- Mapear o cronograma estimado para a viabilidade de ataques quânticos às infraestruturas atuais ("**Q-Day**").
- Compreender a diferença teórica entre métodos criptográficos clássicos e algoritmos resistentes a computadores quânticos (**PQC**).
- Analisar as recomendações de órgãos regulamentadores (como o **NIST**) para a migração de sistemas legados.
- Testar a capacidade de extração e síntese de informações técnicas utilizando o NotebookLM.

## Curadoria de Fontes

Para a criação base de conhecimento e consulta no NotebookLM, foram utilizados os seguintes materiais de referência:

1. **[NIST - Post-Quantum Cryptography Standardization](https://csrc.nist.gov/projects/post-quantum-cryptography)**
   - *Descrição:* Documentação oficial do National Institute of Standards and Technology sobre o processo de padronização de novos algoritmos de chave pública.
   - *Formato:* Portal corporativo / Relatórios técnicos em PDF.
2. **[Shor's Algorithm and the End of RSA (MIT / arXiv)](https://arxiv.org/abs/quant-ph/9508027)**
   - *Descrição:* Artigo acadêmico detalhando a aplicação do algoritmo de Shor e seu impacto matemático na quebra da criptografia assimétrica.
   - *Formato:* Artigo acadêmico.
3. **[The Quantum Threat to Cybersecurity (World Economic Forum)](https://www.weforum.org/reports/the-quantum-threat-to-cybersecurity)**
   - *Descrição:* Relatório focado no impacto estrutural e nas medidas de preparação corporativa contra ameaças quânticas baseadas no conceito de "Harvest Now, Decrypt Later".
   - *Formato:* Relatório executivo.

## Engenharia de Prompts e Diagnóstico de Falhas (Troubleshooting)

A interação com a base de dados via NotebookLM exigiu refinamentos operacionais para evitar respostas generalistas.

### Cenário 1: Conceituação Técnica
> **Prompt Inicial:** Explique como o algoritmo de Shor ameaça o RSA.
>
> **Resultado Obtido:** A ferramenta retornou um resumo histórico do RSA e mencionou que computadores quânticos são mais rápidos, falhando em explicar o mecanismo da ameaça.

**Correção Aplicada:** O escopo da pergunta foi estreitado para forçar o foco na operação matemática por trás da quebra.

> **Prompt Refinado:** Com base no documento do MIT, explique especificamente como o algoritmo de Shor reduz a complexidade temporal da fatoração de inteiros em comparação com os melhores algoritmos clássicos disponíveis para quebrar o RSA.
>
> **Resposta Efetiva:** O sistema conseguiu detalhar a mudança de **tempo exponencial para tempo polinomial** e o consequente impacto prático na viabiliade da extração das chaves, entregando o valor técnico esperado.

### Cenário 2: Planejamento Estratégico e Corporativo
> **Prompt Inicial:** O que as empresas devem fazer para se defender dessa ameaça?
>
> **Resultado Obtido:** Listagem genérica contendo recomendações amplas como "investir em pesquisa" e "comprar novos equipamentos".

**Correção Aplicada:** Direcionamento mais rígido do prompt referenciando o documento do World Economic Forum, demandando ações de curto prazo.

> **Prompt Refinado:** Quais são as três principais medidas de mitigação recomendadas pelo relatório do WEF para organizações de grande porte se prepararem para o "Q-Day", focando exclusivamente em sistemas de TI legados e processos?
>
> **Resposta Efetiva:** O retorno trouxe o foco correto: adoção de defesas contra a captura prévia de dados (**Harvest Now, Decrypt Later**), construção de um **inventário criptográfico completo** e a transição para arquiteturas de software "**cripto-ágeis**".

## Miniguia de Estudo Técnico

Com base nas fontes consolidadas, os fundamentos técnicos para o entendimento do cenário foram sintetizados abaixo:

### 1. A Ameaça à Criptografia Assimétrica
O principal risco que a computação quântica impõe está focado nos algoritmos de chave pública (Assimétricos), como o **RSA** (Rivest-Shamir-Adleman) e o **ECC** (Elliptic Curve Cryptography). A segurança desses modelos pressupõe que algoritmos tradicionais demandariam um tempo computacional inviável para executar a fatoração de números primos gigantescos. Um computador quântico com qubits lógicos suficientes, executando o **algoritmo de Shor**, transforma o problema em uma equação solucionável em **tempo polinomial**.

### 2. O Risco de Exfiltração Antecipada (HNDL)
O cenário HNDL (**Harvest Now, Decrypt Later** - "Colher agora, descriptografar depois") é o principal vetor de urgência para a transição algorítmica. Atores estatais e grupos focados em espionagem já interceptam ativamente tráfego criptografado no presente. Mesmo não tendo a chave de descriptografia imediata, os dados confidenciais com vida útil longa (como registros médicos, segredos de estado ou propriedade intelectual) ficam armazenados para serem descriptografados na primeira janela de chegada da tecnologia quântica comercial.

### 3. Criptografia Pós-Quântica (Post-Quantum Cryptography - PQC)
É um equívoco comum assumir que defender-se de ataques quânticos requer o uso estrutural de computadores quânticos. O **PQC** refere-se à nova geração padrão de criptografia projetada para operar no **hardware clássico atual** (servidores padrão, smartphones e redes estruturais), mas construída sobre modelos matemáticos inéditos que são, teoricamente, intratáveis e seguros tanto para algoritmos de ataques convencionais quanto para algoritmos quânticos documentados (ex: **Lattice-based cryptography**).

### Glossário Técnico

- **Q-Day:** Ponto de inflexão temporal teórico em que a tecnologia de processamento quântico alcançará maturidade suficiente para quebrar amplamente a criptografia assimétrica moderna em uso.
- **Qubit:** A unidade base de processamento da informação quântica, que explora o princípio da superposição para realizar cálculos exponenciais simultaneamente.
- **Cripto-Agilidade:** O princípio de arquitetura de software e sistemas operacionais focado na rápida substituição e remediação de fluxos criptográficos sem a necessidade de reescrever bibliotecas ou sistemas centrais inteiros.
- **Algoritmo de Shor:** Algoritmo de processamento computacional quântico documentado para fatoração rápida de inteiros. É o vetor matemático primordial que justifica a vulnerabilidade técnica das chaves RSA e logaritmos discretos.

## Conclusão e Impacto no Negócio

A preparação corporativa para a era da computação quântica e o PQC não é apenas um problema de engenharia ou de atualização de bibliotecas de software, mas sim um desafio crítico de **governança de TI e gestão de riscos**. A adequação começa hoje, com a estruturação de um inventário detalhado de ativos criptográficos em uso na companhia e a adoção de políticas de segurança mais sólidas. O foco deve ser garantir a **cripto-agilidade** sistêmica, mitigando especialmente exposições futuras a ameaças do tipo *Harvest Now, Decrypt Later* antes da chegada do efetivo Q-Day. 

## Próximos Passos

Como o aprendizado neste campo é um processo iterativo e contínuo, os próximos marcos de desenvolvimento incluem:
- Acompanhar as próximas publicações e drafts finais de padronização do NIST para novos algoritmos.
- Mapear ferramentas de varredura que auxiliam na descoberta estrutural de bibliotecas criptográficas (inventariamento).
- Testar a implementação de algoritmos PQC (como CRYSTALS-Kyber/Dilithium) em um ambiente controlado de laboratório ou homologação, para validar o impacto em desempenho e latência.
