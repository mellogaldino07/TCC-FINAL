Corrente Solidária

Plataforma web que conecta comércios e ONGs para doações e vendas sociais de alimentos, roupas e itens de higiene. O comércio doa lotes, a ONG recebe e confirma a entrega, e o comércio é recompensado com cashback, metas solidárias e participação em campanhas.

Projeto desenvolvido como Trabalho de Conclusão de Curso (TCC).

Funcionalidades

Comércio

Cadastro de lotes de doação para uma ONG parceira ou para uma campanha
Planos anuais (Básico, Profissional e Premium) com limite mensal de doações e percentual de cashback
Cashback creditado automaticamente quando a doação é entregue, com extrato e resgate
Metas solidárias com bônus em cashback
Vitrine de produtos para doação ou venda, com busca por raio em km a partir do CEP
Ofertas de entrega para as demandas publicadas pelas ONGs

ONG

Aceite, recusa e confirmação de recebimento das doações
Criação de campanhas com meta em kg e premiação, com ranking dos comércios participantes
Publicação de demandas de itens e análise das ofertas recebidas

Administrador

Painel para gerenciar usuários, categorias e campanhas

Para todos

Chat entre comércio e ONG, vinculado a produtos e demandas
Notificações, dashboard por perfil e recuperação de senha
Tecnologias
Camada	Tecnologias
Front-end	React 19, TypeScript, Vite, Tailwind CSS 4, Radix UI, Lucide
Back-end	Node.js, Express 4, JWT, bcryptjs, Multer
Banco de dados	SQLite (better-sqlite3), criado e populado automaticamente
Serviços externos	ViaCEP e OpenStreetMap Nominatim (CEP para coordenadas)
Estrutura do projeto
├── src/                  # Front-end React
│   ├── pages/            # Dashboard, login, assinatura e painel admin
│   ├── components/       # Chat, demandas, produtos, proximidade e seções da landing page
│   ├── contexts/         # Autenticação
│   └── lib/              # Cliente da API e roteador
├── server/               # API Express
│   ├── routes/           # auth, doacoes, campanhas, planos, cashback, metas, chat...
│   ├── middleware/       # Autenticação JWT e upload de arquivos
│   ├── database.js       # Criação das tabelas e dados iniciais (seed)
│   └── index.js          # Entrada do servidor
└── database/
    └── corrente_solidaria.sql   # Script MySQL de modelagem (referência)
Como executar

Pré-requisito: Node.js 20.19 ou superior.

1. Back-end
bash
cd server
npm install
npm start

A API sobe em http://localhost:3001. Na primeira execução o banco SQLite é criado e populado com dados de demonstração. Para recarregar automaticamente durante o desenvolvimento, use npm run dev.

2. Front-end

Em outro terminal, na raiz do projeto:

bash
npm install
npm run dev

O front-end abre em http://localhost:5173.

Variáveis de ambiente (opcionais)
Variável	Onde	Padrão	Uso
PORT	server	3001	Porta da API
JWT_SECRET	server	valor de desenvolvimento	Segredo dos tokens. Defina um valor próprio em produção.
VITE_API_BASE_URL	front-end	http://localhost:3001	URL da API
Scripts do front-end
Comando	Descrição
npm run dev	Servidor de desenvolvimento
npm run build	Verificação de tipos e build de produção
npm run lint	Análise com Oxlint
npm run preview	Pré-visualização do build
Contas de demonstração
Perfil	E-mail	Senha
Comércio	comercio@demo.com	demo123
ONG	ong@demo.com	demo123
Planos e cashback
Plano	Anuidade	Doações por mês	Cashback
Básico	R$ 99	10	2%
Profissional	R$ 249	50	5%
Premium	R$ 499	Ilimitadas	8%

O cashback é calculado sobre o valor estimado do lote e creditado quando a doação chega ao status entregue.

Ciclo da doação

pendente → aceita → em_transito → entregue

Uma doação pendente também pode ser recusada pela ONG ou cancelada pelo comércio. Ao ser entregue, o sistema credita o cashback, atualiza as metas e notifica as partes.

API

Todas as rotas ficam sob /api e, exceto login e cadastro, exigem o cabeçalho Authorization: Bearer <token>.

Módulo	Descrição
/api/auth	Cadastro, login, usuário atual e redefinição de senha
/api/doacoes	Lotes de doação e mudança de status
/api/dashboard	Indicadores por perfil
/api/planos	Planos e assinatura
/api/cashback	Saldo, extrato e resgate
/api/metas	Metas solidárias e progresso
/api/campanhas	Campanhas, participação e ranking
/api/demandas	Demandas das ONGs e ofertas de entrega
/api/produtos	Vitrine de produtos para doação ou venda
/api/proximidade	Busca por CEP e raio
/api/chat	Conversas e mensagens
/api/notificacoes	Notificações do usuário
/api/ongs	Listagem de ONGs
/api/admin	Rotas do painel administrativo
Observações
O pagamento dos planos e a redefinição de senha são simulados nesta versão: não há cobrança real nem envio de e-mail.
O arquivo database/corrente_solidaria.sql é uma modelagem em MySQL para consulta. A aplicação em execução usa SQLite.
Os arquivos enviados pelos usuários ficam em server/uploads.
