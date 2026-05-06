# BoilerPlate AI

Boilerplate genérico para iniciar projetos que usam IA na concepção, planejamento, documentação, implementação e evolução.

Este repositório existe para acelerar o começo do projeto sem forçar domínio, stack ou arquitetura antes da hora.

## Como derivar um novo projeto (recomendado)

Sua sugestão está correta: o ideal e criar um novo repositório para o projeto derivado, sem herdar o historico do boilerplate.

Opcoes recomendadas, em ordem de preferencia:

1. GitHub: use o botao "Use this template" para gerar um novo repositório sem historico.
2. Local: copie ou clone o boilerplate, renomeie a pasta para o nome do projeto, apague `.git/`, rode `git init` e conecte em um remoto novo.

Fluxo local sugerido:

1. Renomeie a pasta para um nome coerente com o projeto.
2. Remova a pasta `.git` herdada do boilerplate.
3. Inicialize um repositório novo com `git init`.
4. Crie o remoto do novo projeto e aponte `origin` para ele.
5. Faça o primeiro commit ja com identidade do projeto derivado.

## Start Here

1. Abra esta pasta em um novo workspace do VS Code.
2. Preencha o arquivo `BluePrint.md` com o contexto real do novo projeto.
3. Use o chat para derivar a documentação estratégica a partir do blueprint.
4. Substitua este `README.md` pelo README real do projeto assim que a identidade e o escopo estiverem definidos.
5. Só então avance para código, contratos, infraestrutura e automações específicas.

## O que este boilerplate entrega

- Estrutura mínima para documentação estratégica.
- Instruções-base para colaboração com IA.
- Placeholder de governança, arquitetura e planejamento.
- Espaço neutro para projetos diferentes nascerem com o mesmo método.

## O que este boilerplate não define

- Produto final.
- Regras de negócio do seu projeto.
- Arquitetura definitiva.
- Stack obrigatória.
- Integrações externas específicas.

## Arquivos iniciais importantes

- `BluePrint.md`: fonte primária do projeto.
- `docs/README.md`: índice da documentação.
- `.github/copilot-instructions.md`: instruções-base para o agente.
- `docs/governance/`: governança e colaboração.
- `docs/architecture/`: arquitetura derivada do blueprint.
- `docs/planning/`: plano de implementação derivado do blueprint.

## Regra para o README da raiz

Este `README.md` é intencionalmente transitório.

Ele serve como frontpage do repositório no GitHub enquanto o projeto ainda está em fase de definição. Depois que `BluePrint.md` estiver preenchido e a documentação estratégica tiver sido gerada, a recomendação é substituir este arquivo pelo README real do projeto.

Se você preferir um fluxo mais rígido, pode apagar este `README.md` da raiz antes de começar a geração dos arquivos derivados do blueprint. Ainda assim, a melhor prática tende a ser substituir, e não simplesmente remover, para que a frontpage do repositório continue útil.

## Próxima tarefa esperada

Transformar o conteúdo de `BluePrint.md` em documentação estratégica do projeto, incluindo:

- `docs/governance/Manifest.md`
- `docs/governance/Constitution.md`
- `docs/governance/Agents.md`
- `docs/governance/Guardrails.md`
- `docs/architecture/Architecture.md`
- `docs/planning/Implementation-Plan.md`
- atualização deste `README.md` para a versão específica do projeto

## Sugestão prática

Trate este repositório como um starter kit de processo. O projeto real começa quando o blueprint estiver bom o suficiente para orientar documentação, decisões e implementação sem chute.
