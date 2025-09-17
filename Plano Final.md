# Plano Final: Seu Guia de Execução Rápida

Analisado e refinado por Jules. Este é o seu roteiro otimizado para o máximo impacto no menor tempo possível.

---

### Tarefa 1: Preparação do Ambiente (A Fundação)

*   **Sua Missão:** Transformar seu fork do `adote-facil` em um repositório independente e privado no GitHub.
*   **Impacto Estratégico:** Garante que o projeto seja visto como 100% seu e te dá um ambiente seguro para trabalhar.
*   **Estimativa de Tempo:** 1 hora

#### Como Acelerar (Passos Práticos):

Use a CLI do GitHub (`gh`) para fazer isso em minutos. Se não tiver, instale com `brew install gh` (macOS) ou `winget install GitHub.cli` (Windows).

1.  **Clone o repositório existente como um espelho:**
    ```bash
    git clone --mirror https://gitlab.com/SiriusDev-08/adote-facil.git
    cd adote-facil.git
    ```

2.  **Crie um novo repositório privado no GitHub e envie o código:**
    ```bash
    gh repo create seu-novo-nome-de-repo --private --source=. --push
    ```
    Este comando cria o repositório no GitHub e empurra todo o histórico de commits e tags para ele.

---

### Tarefa 2: O Dockerfile de Produção (A Vitória Rápida)

*   **Sua Missão:** Refatorar o Dockerfile do back-end para utilizar a técnica de multi-stage build.
*   **Impacto Estratégico:** Resultado rápido e mensurável. Reduzir o tamanho da imagem Docker é uma prova concreta de conhecimento em DevOps.
*   **Estimativa de Tempo:** 2 a 4 horas

#### Como Acelerar (Passos Práticos):

Use este template como base para seu `Dockerfile`. Adapte os nomes de pastas e o comando de inicialização se necessário.

```dockerfile
# ---- Estágio 1: Build ----
# Use uma imagem completa do Node para instalar dependências de forma segura
FROM node:18 AS builder

WORKDIR /app

# Copie os arquivos de manifesto de dependências primeiro para aproveitar o cache do Docker
COPY package.json package-lock.json ./

# Instale TODAS as dependências, incluindo as de desenvolvimento
RUN npm install

# Copie o restante do código-fonte
COPY . .

# (Opcional) Se você tiver um passo de build (ex: TypeScript), adicione aqui
# RUN npm run build

# ---- Estágio 2: Produção ----
# Use uma imagem leve e segura para a versão final
FROM node:18-alpine

WORKDIR /app

# Copie apenas as dependências de PRODUÇÃO do estágio de build
COPY --from=builder /app/node_modules ./node_modules
# Copie o código-fonte da aplicação
COPY . .


# Exponha a porta que a aplicação usa
EXPOSE 3001

# Comando para iniciar a aplicação
CMD [ "node", "src/index.js" ] # <-- Adapte o caminho para seu arquivo de entrada
```

**Para verificar o resultado:**
Construa a imagem (`docker build -t adote-facil-prod .`) e compare o tamanho final com o da imagem antiga usando `docker images`. A diferença será impressionante.

---

### Tarefa 3: Back-end Profissional (Logs Estruturados)

*   **Sua Missão:** Substituir os `console.log` por um logger estruturado como o Pino.
*   **Impacto Estratégico:** Sinaliza maturidade. Mostra que você pensa em como o código será operado e depurado.
*   **Estimativa de Tempo:** 2 a 3 horas

#### Como Acelerar (Passos Práticos):

1.  **Instale o Pino e o pino-pretty para logs legíveis em desenvolvimento:**
    ```bash
    npm install pino pino-pretty
    ```

2.  **Crie um módulo de logger central:**
    Crie um arquivo (ex: `src/config/logger.js`):
    ```javascript
    const pino = require('pino');

    // Configuração para ter logs bonitos em dev, e JSON em prod
    const logger = pino({
      level: process.env.LOG_LEVEL || 'info',
      transport: process.env.NODE_ENV !== 'production'
        ? {
            target: 'pino-pretty',
            options: {
              colorize: true,
              translateTime: 'SYS:dd-mm-yyyy HH:MM:ss',
              ignore: 'pid,hostname',
            },
          }
        : undefined,
    });

    module.exports = logger;
    ```

3.  **Use o "Find and Replace" do seu editor (Ex: VS Code):**
    *   Procure por `console.log` e substitua por `logger.info`.
    *   Procure por `console.error` e substitua por `logger.error`.
    *   No início de cada arquivo modificado, adicione a importação: `const logger = require('./config/logger');` (ajuste o caminho conforme necessário).

---

### Tarefa 4: A "Amostra Grátis" de Habilidade (Opcional)

*   **Sua Missão:** Escolha UMA das opções para demonstrar uma habilidade específica.
*   **Impacto Estratégico:** Prova de conceito inteligente e focada.
*   **Estimativa de Tempo:** 2 a 4 horas

#### Como Acelerar (Opção A - Segurança com Zod):

1.  **Instale Zod:** `npm install zod`
2.  **Crie um middleware de validação reutilizável:**
    Crie um arquivo (ex: `src/middleware/validateRequest.js`):
    ```javascript
    const validate = (schema) => (req, res, next) => {
      try {
        schema.parse({
          body: req.body,
          query: req.query,
          params: req.params,
        });
        next();
      } catch (e) {
        return res.status(400).json({ errors: e.errors });
      }
    };
    module.exports = validate;
    ```
3.  **Defina um schema e aplique na rota:**
    No seu arquivo de rotas:
    ```javascript
    const { z } = require('zod');
    const validateRequest = require('../middleware/validateRequest');

    const createUserSchema = z.object({
      body: z.object({
        name: z.string().min(3, 'Nome precisa de no mínimo 3 caracteres'),
        email: z.string().email('Email inválido'),
        password: z.string().min(6, 'Senha precisa de no mínimo 6 caracteres'),
      }),
    });

    // Aplicando na rota de criação de usuário
    router.post('/users', validateRequest(createUserSchema), userController.create);
    ```

#### Como Acelerar (Opção B - UI com Shadcn):

1.  **Siga o guia de instalação oficial do Shadcn/ui:** É a forma mais rápida. Ele irá configurar seu `tailwind.config.js` e `globals.css` automaticamente.
2.  **Adicione um componente, como o Button:**
    ```bash
    npx shadcn-ui@latest add button
    ```
3.  **Refatore um componente simples:**
    Encontre um botão no seu código e substitua-o pelo novo componente. A grande vantagem é que ele se comporta como um componente React normal.
    ```jsx
    import { Button } from "@/components/ui/button" // O caminho pode variar

    // Antes: <button className="btn-legacy">Salvar</button>
    // Depois: <Button>Salvar</Button>
    // Ou com variantes: <Button variant="destructive">Excluir</Button>
    ```

---

### Conclusão de Jules

Este plano é enxuto, focado e cada tarefa adiciona uma camada importante à sua narrativa de entrevista. Execute com calma, entenda o "porquê" de cada passo, e você estará mais do que preparado. Boa sorte.
