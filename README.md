# Conecta Amor (MVP)

Site de namoro 18+ com autenticação, perfis e mensagens privadas. Não inclui fotos, curtidas ou moderação completa nesta versão.

## Configurar
1. Crie um projeto em https://supabase.com/dashboard.
2. No SQL Editor, execute `schema.sql` em um projeto novo.
3. Copie `.env.example` para `.env` e preencha a URL e a chave **publishable** do projeto (nunca use `service_role` no navegador).
4. Execute `npm install` e `npm run dev`.
5. Em Supabase Auth > URL Configuration, defina Site URL e Redirect URLs para o domínio publicado; mantenha confirmação de e-mail ativada.
6. Para hospedar, envie o projeto ao GitHub, importe-o em https://vercel.com, configure as duas variáveis VITE_ no projeto e publique com comando `npm run build`, diretório de saída `dist`.

## Limites e segurança
As mensagens são privadas por políticas RLS do banco, **não criptografadas ponta a ponta**. Teste com duas contas antes de lançar. O cadastro depende da idade informada e não verifica identidade. Antes de uso público, implemente bloqueio, denúncias, moderação, política de privacidade, exclusão de dados, prevenção de abuso/spam e revisão LGPD. O perfil pode ser criado após a confirmação do e-mail e primeiro login.
