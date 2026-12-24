# Privacidade e governança

Antes do piloto: aprovação institucional, inventário de dados, base legal e aviso aos integrantes, retenção, canal de correção, autorização de repositórios, avaliação de provedores e transferência de dados. Acesso mínimo por projeto, anexos privados, logs sanitizados, backups protegidos. Sem monitoramento pessoal, rankings ou decisões automáticas de bolsa. Coordenador aprova entregas, prazos e redistribuição. IA sugere; backend valida. Incidentes: suspender integração afetada, preservar registros necessários e comunicar responsáveis institucionais conforme procedimento aplicável.


JWT curto, refresh rotativo/revogável, validação CSRF/CORS; webhook autenticado e autorização reavaliada no worker. Sentry e provedores LLM recebem somente dados mínimos sanitizados e autorizados; desativar captura de corpos/headers/PII. Não executar código recebido de GitHub, nem acessar URL arbitrária; limites de anexos e revisão de links. Registrar autorização e retenção de snapshots, credenciais em secret store ou variáveis protegidas. Brevo apenas endereço e conteúdo mínimo. Rever políticas de fornecedores antes do piloto.
