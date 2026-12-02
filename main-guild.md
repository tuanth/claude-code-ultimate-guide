
Tôi đang đối chiếu README, quy tắc repo và các thư mục nguồn để tách phần “đọc tài liệu” khỏi phần “chạy công cụ/quizz/MCP”.


Using results of get file and 3 other tool calls

Results of /repos/tuanth/claude-code-ultimate-guide/contents/mcp-server and 3 other tool calls
I’ll keep the repository overview evidence-based and separate “how to read/use” from “how to develop/contribute,” because this repo is primarily documentation plus companion tooling.


Results of /repos/tuanth/claude-code-ultimate-guide/contents/guide and 3 other tool calls

Using results of get file and 3 other tool calls
Điều này là gì
claude-code-ultimate-guide là kho tài liệu và bộ công cụ để học và vận hành Claude Code hiệu quả. Repo giải quyết ba vấn đề:

Học cách dùng Claude Code từ cơ bản đến nâng cao.
Thiết kế agents, skills, hooks, MCP và harness an toàn cho môi trường production.
Cung cấp template, bài kiểm tra, MCP server và tài liệu bilingual để tái sử dụng.
Người dùng chủ yếu gồm developer, tech lead, DevOps/SRE, security engineer, engineering manager và product manager.

Stack
Ngôn ngữ chính: Python, JavaScript, TypeScript, Shell và Typst.
Runtime/framework:
Node.js 18+ cho quiz.
Node.js 18.14.1+ cho MCP server.
Python 3 cho script build, validation và đồng bộ dữ liệu.
Quarto/Typst cho PDF, EPUB và whitepaper.
Thư viện nổi bật:
MCP SDK và Zod cho MCP server.
yaml và tsup cho TypeScript/Node tooling.
Chalk và Inquirer cho CLI quiz.
pre-commit cho chất lượng repository.
GitHub Actions cho CI/CD.
Cách repo được tổ chức
Text
guide/
  ultimate-guide.md       Tài liệu tham khảo chính
  cheatsheet.md           Tra cứu nhanh
  learning-path/          Khóa học theo từng mức
  core/                   Kiến trúc, context, memory, phương pháp
  security/               Hardening, sandbox, privacy, governance
  ecosystem/              MCP, agents, tools, inference
  roles/                  Adoption, learning, evaluation
  ops/                    Observability, metrics, economics
  workflows/              TDD, code review, agent teams, production
  diagrams/               Mermaid và visual architecture

examples/
  agents/                 Custom agents
  skills/                 Skills và slash commands
  hooks/                  Event hooks Bash/PowerShell
  claude-md/              Mẫu CLAUDE.md
  github-actions/         CI/CD workflow
  scripts/                Audit và utility scripts
  config/                 Settings, MCP, git config
  learning-project/       Mini project để thực hành hooks và agents

mcp-server/
  src/tools/              17 công cụ MCP
  src/resources/          7 resources
  src/prompts/            Prompt expert
  content/                Nội dung được đóng gói

quiz/
  src/                    CLI quiz bằng JavaScript
  questions/              Ngân hàng câu hỏi YAML
  scripts/                Đồng bộ câu hỏi với landing repo

machine-readable/
  reference.yaml          Index có cấu trúc cho AI
  llms.txt                LLM navigation
  navigation.json         Điều hướng website
  mcp-product.json        Metadata MCP server

scripts/                  Build, sync, validate, audit, translation
whitepapers/              Ebook và recap cards FR/EN bằng Typst
docs/                     Đánh giá tài nguyên và tài liệu công khai
tools/                    Prompt audit, onboarding và spec validation
assets/, exports/         Ảnh, exports và tài nguyên phát hành
Các luồng chính:

guide/ chứa kiến thức nguồn và các hướng dẫn chuyên sâu.
examples/ biến kiến thức thành agents, hooks, skills và workflows có thể copy.
machine-readable/ và mcp-server/ cung cấp truy cập qua tìm kiếm AI/MCP.
quiz/ kiểm tra kiến thức bằng câu hỏi thực hành.
scripts/ duy trì tính nhất quán, version, exports và link.
whitepapers/ tạo PDF/EPUB và cheat sheet in một trang.
Cách sử dụng
1. Học Claude Code
Cài Claude Code:

bash
# macOS/Linux/WSL
curl -fsSL https://claude.ai/install.sh | bash
PowerShell
# Windows
irm https://claude.ai/install.ps1 | iex
Sau đó mở một project:

bash
cd du-an-cua-ban
claude
Thêm CLAUDE.md để Claude biết lệnh test, ràng buộc và output mong muốn:

Markdown
# Project instructions

## Commands
- Test: `npm test`
- Lint: `npm run lint`

## Boundaries
- Do not edit generated files.
- Do not change dependencies without approval.
- Run relevant tests before claiming completion.
Nơi bắt đầu trong repo:

Người mới: guide/learning-path/README.md
Cơ bản: guide/ultimate-guide.md
Tra cứu nhanh: guide/cheatsheet.md
Bài thực hành: examples/learning-project/
Kiểm tra kiến thức: cd quiz && npm install && npm start
2. Dùng MCP server
Cài MCP server cho Claude Code:

bash
claude mcp add --scope user claude-code-guide -- \
  npx -y claude-code-ultimate-guide-mcp@1.3.8
Các truy vấn phổ biến:

Text
search_guide({ query: "hooks" })
read_section({ path: "..." })

search_examples({ query: "pre-commit lint" })
get_example({ name: "..." })

init_official_docs()
refresh_official_docs()
diff_official_docs()
3. Chạy quiz
bash
cd quiz
npm install
npm start
Ví dụ:

bash
node src/index.js -p senior -t 2,4,7
node src/index.js -p power -c 25
node src/index.js -p junior -d
4. Tái sử dụng template
Copy template phù hợp vào project:

Text
Agents:  .claude/agents/
Skills:  .claude/skills/
Hooks:   .claude/hooks/
Config:  .claude/
Memory:  ./CLAUDE.md
Modes:   ~/.claude/
Windows thay ~/.claude/ bằng %USERPROFILE%\.claude\.

Ví dụ:

bash
cp examples/agents/code-reviewer.md .claude/agents/
cp examples/skills/security-check/SKILL.md .claude/skills/security-check/
Chạy và kiểm tra repo
Không có một server chính cho toàn bộ repo. Các entrypoint chính là:

bash
# Chạy quiz
cd quiz
npm install
npm test
npm start
bash
# Build và test MCP server
cd mcp-server
npm ci
npm run build
npm test
bash
# Kiểm tra phiên bản repository
./scripts/sync-version.sh --check

# Kiểm tra quality hooks
pip install pre-commit
pre-commit run --all-files
Trước khi đóng góp, đọc CONTRIBUTING.md và cập nhật CHANGELOG.md dưới [Unreleased] theo quy tắc của CLAUDE.md.

Try asking
“Giải thích luồng hoạt động trong examples/learning-project/CLAUDE.md.”
“MCP server trong mcp-server/src/server.ts đăng ký tools và resources như thế nào?”
“Template nào trong examples/ phù hợp để review PR và chạy security audit?”
