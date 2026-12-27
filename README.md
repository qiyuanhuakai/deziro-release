# Deziro 发布历史

[官网](https://deziro.qiyuaner.moe/) · [统一校验核心](https://github.com/qiyuanhuakai/dezirosdk) · [发布记录](https://github.com/qiyuanhuakai/deziro-release/commits/main/)

这里保存已批准的产品更新元数据。`main` 采用签名提交、线性历史、禁止强推和删除的规则。第一次启用前 `products` 为空。

- `ledger.json` 在同一次提交中记录产品的签名元数据、版本身份、校验摘要及上一个提交号。历史中已出现的标签不能指向不同的制品。
- 产品的公钥和初始 TUF 根随客户端独立提供。客户端读取官网已部署的目录，校验有效期、序号、产品、目标和归档。请勿把分支地址当作客户端信任根。
- 发布端通过 `dz verify --workspace . --profile release` 重新核验。只有显式指定经过复核的基准提交才会请求晋级。官网只读此仓库。
- 本仓库不存放签名私钥、访问令牌或应用安装程序。程序和构建来源证明随各产品的 GitHub Releases 发布。

本仓库按 [MITNC-1.0](LICENSE) 提供源码。产品及其附件适用各自的许可。
