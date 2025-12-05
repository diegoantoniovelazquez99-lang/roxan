# roxan
docker run -it --rm -v /home/user/data:/workdir markitdown-mcp:latest
# Composer
composer.phar
/vendor/
/composer.lock

# Environment
.env
.env.local
.env.*.local

# Node (si aplica)
node_modules/

# Logs and cache
*.log
cache/
tmp/
storage/*.log
storage/debugbar

# IDEs and editors
.idea/
.vscode/
*.sublime-workspace
*.sublime-project

# System files
.DS_Store
Thumbs.db

# PHPUnit / coverage
.phpunit.result.cache
coverage/

# Build / vendor artifacts
/build/
/dist/