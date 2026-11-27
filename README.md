# 用途
只做一件事：把 Tesla Fleet API 需要的公钥放到
`https://<用户名>.github.io/.well-known/appspecific/com.tesla.3p.public-key.pem`

# 仓库名必须是
`<你的GitHub用户名>.github.io`

# 文件
- `.well-known/appspecific/com.tesla.3p.public-key.pem`   ← 公钥（必须这个路径）
- `.nojekyll`                                             ← 必须！否则带点的目录不会发布
- `index.html`                                            ← 随便占位
