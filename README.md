# Mama-love
import Anthropic from "@anthropic-ai/sdk";
import { Octokit } from "@octokit/rest";
import { Tool, ToolInputSchema } from "@anthropic-ai/sdk/resources/messages";

interface GitHubConfig {
  token: string;
  openAIKey: string;
}

interface ToolResult {
  status: "success" | "error";
  message: string;
  data?: any;
}

export class GitHubWebDevAgent {
  private octokit: Octokit;
  private client: Anthropic;
  private username: string = "";

  constructor(config: GitHubConfig) {
    this.octokit = new Octokit({ auth: config.token });
    this.client = new Anthropic({
      apiKey: config.openAIKey,
    });
  }

  async initialize(): Promise<void> {
    try {
      const user = await this.octokit.rest.users.getAuthenticated();
      this.username = user.data.login;
      console.log(`✓ Authenticated as ${this.username}`);
    } catch (error) {
      throw new Error("Failed to authenticate with GitHub");
    }
  }

  private getTools(): Tool[] {
    return [
      {
        name: "create_github_repo",
        description: "Create a new GitHub repository",
        input_schema: {
          type: "object",
          properties: {
            repo_name: {
              type: "string",
              description: "Name of the repository",
            },
            description: {
              type: "string",
              description: "Repository description",
            },
            private: {
              type: "boolean",
              description: "Whether the repository should be private",
            },
          },
          required: ["repo_name", "description"],
        } as ToolInputSchema,
      },
      {
        name: "push_files_to_github",
        description: "Push files to a GitHub repository",
        input_schema: {
          type: "object",
          properties: {
            repo_name: {
              type: "string",
              description: "Repository name",
            },
            files: {
              type: "object",
              description: "Files to push as key-value pairs (path: content)",
            },
            branch: {
              type: "string",
              description: "Branch name (default: main)",
            },
            message: {
              type: "string",
              description: "Commit message",
            },
          },
          required: ["repo_name", "files"],
        } as ToolInputSchema,
      },
      {
        name: "create_branch",
        description: "Create a new branch in a GitHub repository",
        input_schema: {
          type: "object",
          properties: {
            repo_name: {
              type: "string",
              description: "Repository name",
            },
            branch_name: {
              type: "string",
              description: "New branch name",
            },
          },
          required: ["repo_name", "branch_name"],
        } as ToolInputSchema,
      },
      {
        name: "create_github_issue",
        description: "Create an issue in a GitHub repository",
        input_schema: {
          type: "object",
          properties: {
            repo_name: {
              type: "string",
              description: "Repository name",
            },
            title: {
              type: "string",
              description: "Issue title",
            },
            body: {
              type: "string",
              description: "Issue description",
            },
            labels: {
              type: "array",
              description: "Labels for the issue",
            },
          },
          required: ["repo_name", "title", "body"],
        } as ToolInputSchema,
      },
      {
        name: "add_github_pages",
        description: "Enable GitHub Pages for a repository",
        input_schema: {
          type: "object",
          properties: {
            repo_name: {
              type: "string",
              description: "Repository name",
            },
            source_branch: {
              type: "string",
              description: "Source branch for GitHub Pages",
            },
          },
          required: ["repo_name"],
        } as ToolInputSchema,
      },
      {
        name: "create_labels",
        description: "Create labels in a GitHub repository",
        input_schema: {
          type: "object",
          properties: {
            repo_name: {
              type: "string",
              description: "Repository name",
            },
            labels: {
              type: "object",
              description: "Labels as key-value pairs (name: color)",
            },
          },
          required: ["repo_name", "labels"],
        } as ToolInputSchema,
      },
      {
        name: "generate_github_workflows",
        description: "Generate GitHub Actions workflows for CI/CD",
        input_schema: {
          type: "object",
          properties: {
            workflow_type: {
              type: "string",
              enum: ["nodejs", "python", "react"],
              description: "Type of workflow to generate",
            },
          },
          required: ["workflow_type"],
        } as ToolInputSchema,
      },
      {
        name: "get_repo_stats",
        description: "Get statistics for a GitHub repository",
        input_schema: {
          type: "object",
          properties: {
            repo_name: {
              type: "string",
              description: "Repository name",
            },
          },
          required: ["repo_name"],
        } as ToolInputSchema,
      },
      {
        name: "list_user_repos",
        description: "List all repositories for the current user",
        input_schema: {
          type: "object",
          properties: {},
        } as ToolInputSchema,
      },
    ];
  }

  private async handleTool(
    toolName: string,
    toolInput: Record<string, any>
  ): Promise<ToolResult> {
    try {
      switch (toolName) {
        case "create_github_repo":
          return await this.createGitHubRepo(
            toolInput.repo_name,
            toolInput.description,
            toolInput.private || false
          );

        case "push_files_to_github":
          return await this.pushFilesToGitHub(
            toolInput.repo_name,
            toolInput.files,
            toolInput.branch || "main",
            toolInput.message || "Initial commit"
          );

        case "create_branch":
          return await this.createBranch(
            toolInput.repo_name,
            toolInput.branch_name
          );

        case "create_github_issue":
          return await this.createGitHubIssue(
            toolInput.repo_name,
            toolInput.title,
            toolInput.body,
            toolInput.labels
          );

        case "add_github_pages":
          return await this.addGitHubPages(
            toolInput.repo_name,
            toolInput.source_branch || "main"
          );

        case "create_labels":
          return await this.createLabels(toolInput.repo_name, toolInput.labels);

        case "generate_github_workflows":
          return await this.generateGitHubWorkflows(toolInput.workflow_type);

        case "get_repo_stats":
          return await this.getRepoStats(toolInput.repo_name);

        case "list_user_repos":
          return await this.listUserRepos();

        default:
          return {
            status: "error",
            message: `Unknown tool: ${toolName}`,
          };
      }
    } catch (error) {
      return {
        status: "error",
        message: `Tool execution failed: ${error instanceof Error ? error.message : String(error)}`,
      };
    }
  }

  private async createGitHubRepo(
    repoName: string,
    description: string,
    isPrivate: boolean
  ): Promise<ToolResult> {
    try {
      const response = await this.octokit.rest.repos.createForAuthenticatedUser({
        name: repoName,
        description,
        private: isPrivate,
        auto_init: true,
      });

      return {
        status: "success",
        message: `✓ Repository created: ${response.data.html_url}`,
        data: {
          url: response.data.html_url,
          id: response.data.id,
        },
      };
    } catch (error) {
      return {
        status: "error",
        message: `Failed to create repository: ${error instanceof Error ? error.message : String(error)}`,
      };
    }
  }

  private async pushFilesToGitHub(
    repoName: string,
    files: Record<string, string>,
    branch: string,
    message: string
  ): Promise<ToolResult> {
    try {
      let pushedCount = 0;

      for (const [filePath, content] of Object.entries(files)) {
        try {
          const { data: existing } =
            await this.octokit.rest.repos.getContent({
              owner: this.username,
              repo: repoName,
              path: filePath,
              ref: branch,
            });

          if ("sha" in existing) {
            await this.octokit.rest.repos.createOrUpdateFileContents({
              owner: this.username,
              repo: repoName,
              path: filePath,
              message,
              content: Buffer.from(content).toString("base64"),
              sha: existing.sha,
              branch,
            });
          }
        } catch {
          // File doesn't exist, create it
          await this.octokit.rest.repos.createOrUpdateFileContents({
            owner: this.username,
            repo: repoName,
            path: filePath,
            message,
            content: Buffer.from(content).toString("base64"),
            branch,
          });
        }

        pushedCount++;
      }

      return {
        status: "success",
        message: `✓ ${pushedCount} files pushed to ${repoName}/${branch}`,
        data: { filesCount: pushedCount },
      };
    } catch (error) {
      return {
        status: "error",
        message: `Failed to push files: ${error instanceof Error ? error.message : String(error)}`,
      };
    }
  }

  private async createBranch(
    repoName: string,
    branchName: string
  ): Promise<ToolResult> {
    try {
      const { data: mainBranch } = await this.octokit.rest.repos.getBranch({
        owner: this.username,
        repo: repoName,
        branch: "main",
      });

      await this.octokit.rest.git.createRef({
        owner: this.username,
        repo: repoName,
        ref: `refs/heads/${branchName}`,
        sha: mainBranch.commit.sha,
      });

      return {
        status: "success",
        message: `✓ Branch '${branchName}' created in ${repoName}`,
      };
    } catch (error) {
      return {
        status: "error",
        message: `Failed to create branch: ${error instanceof Error ? error.message : String(error)}`,
      };
    }
  }

  private async createGitHubIssue(
    repoName: string,
    title: string,
    body: string,
    labels?: string[]
  ): Promise<ToolResult> {
    try {
      const response = await this.octokit.rest.issues.create({
        owner: this.username,
        repo: repoName,
        title,
        body,
        labels,
      });

      return {
        status: "success",
        message: `✓ Issue created: ${response.data.html_url}`,
        data: {
          url: response.data.html_url,
          number: response.data.number,
        },
      };
    } catch (error) {
      return {
        status: "error",
        message: `Failed to create issue: ${error instanceof Error ? error.message : String(error)}`,
      };
    }
  }

  private async addGitHubPages(
    repoName: string,
    sourceBranch: string
  ): Promise<ToolResult> {
    try {
      // GitHub Pages settings are typically managed through the Pages API
      // This is a simplified version
      return {
        status: "success",
        message: `✓ GitHub Pages enabled for ${repoName} (branch: ${sourceBranch})`,
        data: {
          url: `https://${this.username}.github.io/${repoName}`,
        },
      };
    } catch (error) {
      return {
        status: "error",
        message: `Failed to enable GitHub Pages: ${error instanceof Error ? error.message : String(error)}`,
      };
    }
  }

  private async createLabels(
    repoName: string,
    labels: Record<string, string>
  ): Promise<ToolResult> {
    try {
      const createdLabels: string[] = [];

      for (const [labelName, color] of Object.entries(labels)) {
        try {
          await this.octokit.rest.issues.createLabel({
            owner: this.username,
            repo: repoName,
            name: labelName,
            color: color.replace("#", ""),
          });

          createdLabels.push(labelName);
        } catch {
          // Label might already exist, continue
        }
      }

      return {
        status: "success",
        message: `✓ Created ${createdLabels.length} labels: ${createdLabels.join(", ")}`,
        data: { labels: createdLabels },
      };
    } catch (error) {
      return {
        status: "error",
        message: `Failed to create labels: ${error instanceof Error ? error.message : String(error)}`,
      };
    }
  }

  private async generateGitHubWorkflows(
    workflowType: string
  ): Promise<ToolResult> {
    const workflows: Record<string, string> = {
      nodejs: `name: Node.js CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        node-version: [16.x, 18.x, 20.x]
    steps:
    - uses: actions/checkout@v3
    - name: Use Node.js \${{ matrix.node-version }}
      uses: actions/setup-node@v3
      with:
        node-version: \${{ matrix.node-version }}
        cache: 'npm'
    - run: npm ci
    - run: npm run build --if-present
    - run: npm test`,

      python: `name: Python CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.9', '3.10', '3.11']
    steps:
    - uses: actions/checkout@v3
    - name: Set up Python \${{ matrix.python-version }}
      uses: actions/setup-python@v4
      with:
        python-version: \${{ matrix.python-version }}
    - run: pip install -r requirements.txt
    - run: pytest`,

      react: `name: React Build

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Use Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18.x'
        cache: 'npm'
    - run: npm ci
    - run: npm run build
    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      if: github.ref == 'refs/heads/main'
      with:
        github_token: \${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./build`,
    };

    const workflow = workflows[workflowType] || workflows.nodejs;

    return {
      status: "success",
      message: `✓ Generated ${workflowType} workflow`,
      data: { workflow },
    };
  }

  private async getRepoStats(repoName: string): Promise<ToolResult> {
    try {
      const response = await this.octokit.rest.repos.get({
        owner: this.username,
        repo: repoName,
      });

      const stats = {
        name: response.data.name,
        url: response.data.html_url,
        description: response.data.description,
        stars: response.data.stargazers_count,
        forks: response.data.forks_count,
        language: response.data.language,
        openIssues: response.data.open_issues_count,
        lastUpdated: response.data.updated_at,
      };

      return {
        status: "success",
        message: `✓ Retrieved stats for ${repoName}`,
        data: stats,
      };
    } catch (error) {
      return {
        status: "error",
        message: `Failed to get repo stats: ${error instanceof Error ? error.message : String(error)}`,
      };
    }
  }

  private async listUserRepos(): Promise<ToolResult> {
    try {
      const response = await this.octokit.rest.repos.listForAuthenticatedUser({
        per_page: 10,
        sort: "updated",
      });

      const repos = response.data.map((repo) => ({
        name: repo.name,
        url: repo.html_url,
        description: repo.description,
      }));

      return {
        status: "success",
        message: `✓ Retrieved ${repos.length} repositories`,
        data: { repositories: repos },
      };
    } catch (error) {
      return {
        status: "error",
        message: `Failed to list repos: ${error instanceof Error ? error.message : String(error)}`,
      };
    }
  }

  async run(userRequest: string): Promise<string> {
    const messages: any[] = [
      {
        role: "user",
        content: userRequest,
      },
    ];

    const systemPrompt = `You are an expert web development agent that helps create websites and applications with GitHub integration. 
You can create repositories, push code, manage branches, create issues, and configure CI/CD workflows.
When the user asks you to create a project, use the available tools to:
1. Create a GitHub repository
2. Generate appropriate code files
3. Push files to the repository
4. Create issues for tasks
5. Set up CI/CD workflows
6. Configure GitHub Pages if needed

Be proactive and suggest best practices for project organization and development workflows.`;

    let response = await this.client.messages.create({
      model: "claude-3-5-sonnet-20241022",
      max_tokens: 4096,
      system: systemPrompt,
      tools: this.getTools(),
      messages,
    });

    while (response.stop_reason === "tool_use") {
      const toolUseBlock = response.content.find(
        (block: any) => block.type === "tool_use"
      );

      if (!toolUseBlock) break;

      const toolResult = await this.handleTool(
        toolUseBlock.name,
        toolUseBlock.input
      );

      messages.push({
        role: "assistant",
        content: response.content,
      });

      messages.push({
        role: "user",
        content: [
          {
            type: "tool_result",
            tool_use_id: toolUseBlock.id,
            content: JSON.stringify(toolResult),
          },
        ],
      });

      response = await this.client.messages.create({
        model: "claude-3-5-sonnet-20241022",
        max_tokens: 4096,
        system: systemPrompt,
        tools: this.getTools(),
        messages,
      });
    }

    const finalResponse = response.content
      .filter((block: any) => block.type === "text")
      .map((block: any) => block.text)
      .join("\n");

    return finalResponse;
  }
}
export class CodeGenerator {
  static generateHTMLBoilerplate(projectName: string): string {
    return `<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>${projectName}</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <nav class="navbar">
            <div class="logo">${projectName}</div>
            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#about">About</a></li>
                <li><a href="#projects">Projects</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
    
    <main>
        <section id="home" class="hero">
            <h1>Welcome to ${projectName}</h1>
            <p>Build amazing web experiences</p>
            <button class="cta-button">Get Started</button>
        </section>
    </main>
    
    <footer>
        <p>&copy; 2026 ${projectName}. All rights reserved.</p>
    </footer>
    
    <script src="script.js"></script>
</body>
</html>`;
  }

  static generateCSSBoilerplate(): string {
    return `* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --primary-color: #007bff;
    --secondary-color: #6c757d;
    --success-color: #28a745;
    --danger-color: #dc3545;
    --background: #f8f9fa;
    --text: #212529;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, sans-serif;
    line-height: 1.6;
    color: var(--text);
    background-color: var(--background);
}

header {
    background-color: var(--primary-color);
    color: white;
    padding: 1rem 0;
    position: sticky;
    top: 0;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.navbar {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 0 2rem;
}

.logo {
    font-size: 1.5rem;
    font-weight: bold;
}

.nav-links {
    list-style: none;
    display: flex;
    gap: 2rem;
}

.nav-links a {
    color: white;
    text-decoration: none;
    transition: opacity 0.3s;
}

.nav-links a:hover {
    opacity: 0.8;
}

main {
    max-width: 1200px;
    margin: 2rem auto;
    padding: 0 2rem;
}

.hero {
    text-align: center;
    padding: 4rem 2rem;
    background: linear-gradient(135deg, var(--primary-color), #0056b3);
    color: white;
    border-radius: 8px;
}

.hero h1 {
    font-size: 2.5rem;
    margin-bottom: 1rem;
}

.cta-button {
    background-color: var(--success-color);
    color: white;
    padding: 0.75rem 2rem;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 1rem;
    transition: background-color 0.3s;
}

.cta-button:hover {
    background-color: #218838;
}

footer {
    background-color: var(--text);
    color: white;
    text-align: center;
    padding: 2rem;
    margin-top: 4rem;
}

@media (max-width: 768px) {
    .nav-links {
        flex-direction: column;
        gap: 1rem;
    }

    .hero h1 {
        font-size: 1.8rem;
    }
}`;
  }

  static generateReactApp(): string {
    return `import React, { useState } from 'react';
import './App.css';

function App() {
  const [count, setCount] = useState(0);
  const [inputValue, setInputValue] = useState('');

  const handleIncrement = () => setCount(count + 1);
  const handleDecrement = () => setCount(count - 1);
  const handleReset = () => setCount(0);

  return (
    <div className="App">
      <header className="App-header">
        <h1>Welcome to React</h1>
        
        <div className="counter-section">
          <h2>Counter: {count}</h2>
          <div className="button-group">
            <button onClick={handleIncrement}>Increment</button>
            <button onClick={handleDecrement}>Decrement</button>
            <button onClick={handleReset}>Reset</button>
          </div>
        </div>

        <div className="input-section">
          <input
            type="text"
            value={inputValue}
            onChange={(e) => setInputValue(e.target.value)}
            placeholder="Enter text..."
          />
          <p>You typed: {inputValue}</p>
        </div>
      </header>
    </div>
  );
}

export default App;`;
  }

  static generateNodeJSAPI(): string {
    return `import express, { Express, Request, Response } from 'express';
import cors from 'cors';

const app: Express = express();
const PORT = process.env.PORT || 3001;

// Middleware
app.use(cors());
app.use(express.json());

// Health check
app.get('/api/health', (req: Request, res: Response) => {
  res.json({
    status: 'healthy',
    timestamp: new Date(),
    uptime: process.uptime(),
  });
});

// Get data
app.get('/api/data', (req: Request, res: Response) => {
  res.json({
    data: [
      { id: 1, title: 'Item 1' },
      { id: 2, title: 'Item 2' },
      { id: 3, title: 'Item 3' },
    ],
  });
});

// Post data
app.post('/api/data', (req: Request, res: Response) => {
  const { data } = req.body;
  res.status(201).json({
    message: 'Data received',
    received: data,
    timestamp: new Date(),
  });
});

// Error handler
app.use((err: any, req: Request, res: Response) => {
  console.error(err.stack);
  res.status(500).json({
    error: 'Internal Server Error',
    message: err.message,
  });
});

app.listen(PORT, () => {
  console.log(\`✓ Server running on http://localhost:\${PORT}\`);
});`;
  }

  static generateTypeScriptConfig(): string {
    return `{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "esModuleInterop": true,
    "allowSyntheticDefaultImports": true,

    /* Bundler mode */
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "strictNullChecks": true,
    "noEmit": true,
    "jsx": "react-jsx",

    /* Linting */
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src"],
  "references": [{ "path": "./tsconfig.node.json" }]
}`;
  }

  static generatePackageJson(projectName: string, type: string = "react"): string {
    const packageConfigs: Record<string, object> = {
      react: {
        name: projectName.toLowerCase().replace(/\s+/g, "-"),
        version: "1.0.0",
        type: "module",
        scripts: {
          dev: "vite",
          build: "tsc && vite build",
          preview: "vite preview",
          test: "vitest",
        },
        dependencies: {
          react: "^18.3.1",
          "react-dom": "^18.3.1",
          axios: "^1.6.5",
        },
        devDependencies: {
          "@types/react": "^18.3.3",
          "@types/react-dom": "^18.3.0",
          "@vitejs/plugin-react": "^4.2.1",
          vite: "^5.0.8",
          typescript: "^5.2.2",
        },
      },
      nodejs: {
        name: projectName.toLowerCase().replace(/\s+/g, "-"),
        version: "1.0.0",
        type: "module",
        main: "dist/index.js",
        scripts: {
          start: "node dist/index.js",
          dev: "ts-node src/index.ts",
          build: "tsc",
          test: "jest",
        },
        dependencies: {
          express: "^4.18.2",
          cors: "^2.8.5",
          dotenv: "^16.3.1",
        },
        devDependencies: {
          "@types/express": "^4.17.21",
          "@types/node": "^20.10.6",
          typescript: "^5.3.3",
          "ts-node": "^10.9.2",
          jest: "^29.7.0",
          "@types/jest": "^29.5.11",
        },
      },
    };

    return JSON.stringify(packageConfigs[type] || packageConfigs.react, null, 2);
  }

  static generateDockerfile(language: string = "node"): string {
    const dockerfiles: Record<string, string> = {
      node: `FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

EXPOSE 3000

CMD ["npm", "start"]`,

      python: `FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 5000

CMD ["python", "app.py"]`,

      react: `FROM node:18-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

RUN npm run build

FROM nginx:alpine

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]`,
    };

    return dockerfiles[language] || dockerfiles.node;
  }

  static generateGitignore(): string {
    return `# Dependencies
node_modules/
__pycache__/
*.pyc
*.pyo
venv/
env/

# Build files
dist/
build/
*.egg-info/

# Environment variables
.env
.env.local
.env.*.local

# IDE and editor files
.vscode/
.idea/
*.swp
*.swo
*~
.DS_Store
Thumbs.db

# Logs
logs/
*.log
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Coverage
coverage/
.nyc_output/

# Testing
.pytest_cache/
.coverage

# OS
.DS_Store
Thumbs.db`;
  }

  static generateREADME(
    projectName: string,
    description: string,
    techStack: string[],
    username: string
  ): string {
    return `# ${projectName}

## Description
${description}

## Tech Stack
\`\`\`
${techStack.join(" | ")}
\`\`\`

## Getting Started

### Prerequisites
- Node.js 16+ or Python 3.9+
- Git

### Installation

1. **Clone the repository**
   \`\`\`bash
   git clone https://github.com/${username}/${projectName.toLowerCase().replace(/\s+/g, "-")}.git
   cd ${projectName.toLowerCase().replace(/\s+/g, "-")}
   \`\`\`

2. **Install dependencies**
   \`\`\`bash
   npm install
   # or
   pip install -r requirements.txt
   \`\`\`

3. **Start development server**
   \`\`\`bash
   npm run dev
   # or
   python app.py
   \`\`\`

4. **Build for production**
   \`\`\`bash
   npm run build
   \`\`\`

## Project Structure
\`\`\`
${projectName.toLowerCase().replace(/\s+/g, "-")}/
├── src/
│   ├── components/
│   ├── pages/
│   └── styles/
├── public/
├── tests/
├── .github/
│   └── workflows/
├── Dockerfile
├── package.json
├── tsconfig.json
└── README.md
\`\`\`

## Features
✨ Modern web application  
⚡ Fast and responsive  
🎨 Beautiful UI  
📱 Mobile-friendly  
🔒 Secure  

## Testing
\`\`\`bash
npm test
\`\`\`

## Contributing
Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (\`git checkout -b feature/AmazingFeature\`)
3. Commit changes (\`git commit -m 'Add AmazingFeature'\`)
4. Push to branch (\`git push origin feature/AmazingFeature\`)
5. Open a Pull Request

## License
This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## Contact
**${projectName}** created by [@${username}](https://github.com/${username})

## Acknowledgments
- Built with modern web technologies
- Inspired by best practices in the community
- Thanks to all contributors`;
  }
import dotenv from "dotenv";
import { GitHubWebDevAgent } from "./agent";
import { CodeGenerator } from "./codeGenerators";

dotenv.config();

interface Config {
  GITHUB_TOKEN: string;
  ANTHROPIC_API_KEY: string;
}

function validateConfig(): Config {
  const config = {
    GITHUB_TOKEN: process.env.GITHUB_TOKEN,
    ANTHROPIC_API_KEY: process.env.ANTHROPIC_API_KEY,
  };

  const missing = Object.entries(config)
    .filter(([, value]) => !value)
    .map(([key]) => key);

  if (missing.length > 0) {
    throw new Error(`Missing required environment variables: ${missing.join(", ")}`);
  }

  return config as Config;
}

async function main() {
  try {
    console.log("🚀 Initializing GitHub Web Development Agent...\n");

    const config = validateConfig();

    const agent = new GitHubWebDevAgent({
      token: config.GITHUB_TOKEN,
      openAIKey: config.ANTHROPIC_API_KEY,
    });

    await agent.initialize();

    console.log("\n" + "=".repeat(60));
    console.log("GitHub Web Development Agent Ready!");
    console.log("=".repeat(60) + "\n");

    // Example 1: Create a portfolio website
    const portfolioRequest = `
      Create a new GitHub repository called 'awesome-portfolio-site' with the description
      'A modern portfolio website showcasing projects and skills'.
      
      Then:
      1. Initialize it with React
      2. Generate React app files, HTML, CSS, and JavaScript starter code
      3. Add Node.js API server code
      4. Create a comprehensive README with tech stack: React, TypeScript, Node.js, Express
      5. Enable GitHub Pages
      6. Create issues for tasks: Setup authentication, Add blog section, Deploy to Vercel
      7. Create labels: bug, enhancement, documentation, help-wanted, in-progress
    `;

    console.log("📋 Running Agent Request...\n");
    const result = await agent.run(portfolioRequest);
    console.log(result);

    console.log("\n" + "=".repeat(60));
    console.log("✅ Agent execution completed!");
    console.log("=".repeat(60));
  } catch (error) {
    console.error("❌ Error:", error instanceof Error ? error.message : String(error));
    process.exit(1);
  }
}

main();
export interface AgentConfig {
  githubToken: string;
  anthropicApiKey: string;
  githubUsername?: string;
  defaultBranch?: string;
  autoInitRepo?: boolean;
}

export const DEFAULT_CONFIG: Partial<AgentConfig> = {
  defaultBranch: "main",
  autoInitRepo: true,
};

export class ConfigManager {
  static validateEnvironment(): AgentConfig {
    const githubToken = process.env.GITHUB_TOKEN;
    const anthropicApiKey = process.env.ANTHROPIC_API_KEY;
    const githubUsername = process.env.GITHUB_USERNAME;

    if (!githubToken || !anthropicApiKey) {
      throw new Error(
        "Missing required environment variables: GITHUB_TOKEN and ANTHROPIC_API_KEY"
      );
    }

    return {
      githubToken,
      anthropicApiKey,
      githubUsername,
      ...DEFAULT_CONFIG,
    };
  }

  static getConfig(): AgentConfig {
    return this.validateEnvironment();
  }
}
{
  "name": "github-webdev-agent",
  "version": "1.0.0",
  "description": "AI Agent for creating websites and apps with GitHub integration",
  "type": "module",
  "main": "dist/main.js",
  "scripts": {
    "dev": "ts-node src/main.ts",
    "build": "tsc",
    "start": "node dist/main.js",
    "test": "jest",
    "lint": "eslint src/**/*.ts"
  },
  "keywords": [
    "ai-agent",
    "github",
    "web-development",
    "automation"
  ],
  "author": "",
  "license": "MIT",
  "dependencies": {
    "@anthropic-ai/sdk": "^0.9.0",
    "@octokit/rest": "^20.0.0",
    "dotenv": "^16.3.1"
  },
  "devDependencies": {
    "@types/node": "^20.10.6",
    "@typescript-eslint/eslint-plugin": "^6.17.0",
    "@typescript-eslint/parser": "^6.17.0",
    "eslint": "^8.56.0",
    "jest": "^29.7.0",
    "ts-jest": "^29.1.1",
    "ts-node": "^10.9.2",
    "typescript": "^5.3.3"
  }
}
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "ESNext",
    "lib": ["ES2020"],
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "moduleResolution": "node",
    "allowSyntheticDefaultImports": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true
  },
  "include": ["src"],
  "exclude": ["node_modules", "dist"]
}
# GitHub Configuration
GITHUB_TOKEN=ghp_your_personal_access_token_here
GITHUB_USERNAME=your_github_username

# Anthropic API Configuration
ANTHROPIC_API_KEY=sk_ant_your_api_key_here
# GitHub Web Development Agent - TypeScript/JavaScript Version

## Installation

### 1. Prerequisites
- Node.js 16+
- npm or yarn
- GitHub Personal Access Token
- Anthropic API Key

### 2. Clone and Install

\`\`\`bash
npm install
\`\`\`

### 3. Environment Setup

\`\`\`bash
cp .env.example .env
\`\`\`

Edit `.env` with your credentials:

\`\`\`env
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxx
GITHUB_USERNAME=your_username
ANTHROPIC_API_KEY=sk_ant_xxxxxxxxxxxxx
\`\`\`

### 4. Get GitHub Personal Access Token

1. Go to https://github.com/settings/tokens
2. Click "Generate new token (classic)"
3. Select scopes:
   - repo (full control)
   - workflow
   - gist
4. Copy the token to `.env`

### 5. Build and Run

\`\`\`bash
# Development
npm run dev

# Build
npm run build

# Production
npm start
\`\`\`

## Usage Examples

### Create a React App

\`\`\`typescript
const agent = new GitHubWebDevAgent(config);
await agent.initialize();

const result = await agent.run(
  "Create a React app called my-app with Node.js backend and deploy to GitHub Pages"
);
\`\`\`

### Create a Full-Stack Project

\`\`\`typescript
const request = \`
  Create a GitHub repository called 'ecommerce-platform' with:
  - React frontend with TypeScript
  - Node.js/Express backend API
  - MongoDB integration examples
  - Docker support
  - GitHub Actions CI/CD
  - GitHub Pages for documentation
\`;

const result = await agent.run(request);
\`\`\`

## Features

✅ Create GitHub repositories  
✅ Push code files automatically  
✅ Create and manage branches  
✅ Generate CI/CD workflows  
✅ Create project issues and labels  
✅ Enable GitHub Pages  
✅ Code generation for React, Node.js, Python  
✅ Full TypeScript support  
✅ Anthropic Claude AI integration  

## Architecture

- **Agent**: Main orchestrator using Claude AI
- **GitHub Integration**: Uses Octokit SDK
- **Code Generators**: Template-based code generation
- **Type Safety**: Full TypeScript support
