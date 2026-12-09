# Baseline de engenharia: Aurora XAI 2.5

> Registro técnico baseado no estado descrito no repositório; não constitui certificação ou validação externa.

## Identificação e maturidade
- **Projeto:** Aurora XAI 2.5
- **Maturidade observada:** Interface web em desenvolvimento
- **Responsável:** Impulso Digital Soluções em IA
- **Repositório:** https://github.com/felipetjmg1-bit/aurora-xai-2-5

## Escopo verificável
Painel Next.js com React, TypeScript, Tailwind e Recharts. A interface visual não comprova integração com sistemas financeiros/governamentais nem dados operacionais reais.

## Arquitetura observável
Next.js App Router; React; TypeScript; Tailwind CSS; Recharts; Vercel Analytics.

## Instalação e execução
Use os comandos e versões do [README](../README.md) e do lockfile/manifests. Não substituir dependências ou inventar comandos sem validar no ambiente do projeto.

## Plano mínimo de validação
Executar npm ci, lint e build; testar rotas, responsividade, acessibilidade e estados vazios; documentar cada fonte de dados; remover métricas mockadas de telas de produção.

## Segurança, privacidade e limites
Manter segredos no ambiente; não expor dados pessoais; identificar dados mockados; auditar analytics e consentimento.

## Critérios para release
- [ ] Instalação limpa e build/testes reproduzidos.
- [ ] Fontes de dados, serviços externos e variáveis documentados.
- [ ] Dados simulados identificados na interface e na documentação.
- [ ] Acessibilidade, erros e limites testados.
- [ ] Changelog, versão e instruções de rollback atualizados.
- [ ] Evidências publicadas sem segredos ou dados sensíveis.

## Manutenção
Registrar alterações de arquitetura, comportamento e maturidade. Diferenciar planejamento, código implementado, testes executados e validação independente.
