py310) C:\Users\phoen>pip show langchain-core
WARNING: Ignoring invalid distribution -angchain-core (d:\application\anaconda3\envs\py310\lib\site-packages)
Name: langchain-core
Version: 1.0.1

看到你的 `langchain-core` 版本是 `1.0.1`，并且有一个警告提示存在损坏的安装包。让我帮你彻底解决这个问题

```
# ===== 步骤 1: 清理损坏的包 =====
# 手动删除损坏的包目录
# 在 Windows PowerShell 或 CMD 中执行：
# rd /s /q "D:\application\anaconda3\envs\py310\Lib\site-packages\-angchain-core"

# 或者在 Python 中执行清理脚本
# python -c "import shutil; import os; path = r'D:\application\anaconda3\envs\py310\Lib\site-packages\-angchain-core'; os.path.exists(path) and shutil.rmtree(path); print('清理完成')"

# ===== 步骤 2: 完全卸载所有 LangChain 包 =====
pip uninstall langchain langchain-core langchain-community langchain-openai langchain-text-splitters -y

# ===== 步骤 3: 清理 pip 缓存 =====
pip cache purge

# ===== 步骤 4: 重新安装 LangChain v1.0.2 全家桶 =====
pip install --no-cache-dir langchain==1.0.2
pip install --no-cache-dir langchain-core==1.0.2
pip install --no-cache-dir langchain-community==1.0.2
pip install --no-cache-dir langchain-openai==1.0.2
pip install --no-cache-dir pymysql

pip install --no-cache-dir langchain langchain-core langchain-community langchain-openai pymysql


# ===== 步骤 5: 验证安装 =====
pip show langchain-core
python -c "from langchain.chains.sql_database.query import create_sql_query_chain; print('✓ 导入成功!')"
```

删除-angchain-core 文件夹

`--no-cache-dir` 的作用主要有：

1. **避免缓存导致的安装问题**
   - 有时候缓存的包可能损坏或不完整，导致安装失败，用 `--no-cache-dir` 可以跳过缓存。
2. **节省磁盘空间**
   - 安装大量包时，缓存可能占用很多空间，使用这个参数不会生成缓存。
3. **强制重新下载最新包**
   - 即使本地有缓存，pip 也会直接从 PyPI 下载最新版。
