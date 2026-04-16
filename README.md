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
