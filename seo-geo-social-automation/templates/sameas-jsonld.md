# sameAs JSON-LD 模板

> 把已注册的公开主页 URL 填进 `sameAs` 数组，放到官网 `<head>` 或结构化数据里。
> 未注册的平台不要填占位链接；官网字段按实际品牌信息填写。

```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "品牌名称",
  "url": "https://www.example.com",
  "email": "public@example.com",
  "telephone": "+00 000 0000 000",
  "description": "品牌简介，自然包含核心关键词。",
  "logo": "https://www.example.com/logo.png",
  "sameAs": [
    "https://www.facebook.com/你的主页",
    "https://www.instagram.com/你的主页",
    "https://www.youtube.com/@你的频道",
    "https://www.linkedin.com/company/你的公司页",
    "https://x.com/你的账号",
    "https://www.pinterest.com/你的账号",
    "https://www.crunchbase.com/organization/你的公司",
    "https://github.com/你的组织",
    "https://your-blog.example.com"
  ]
}
```

## 填写规则

1. 只填真实可访问的主页 URL；回填后逐个点开验证。
2. 名称、邮箱、电话、域名与各 profile 保持完全一致（NAP 一致性）。
3. 每新增一个平台账号，就把 URL 追加进 `sameAs` 并重新验证。
4. 若官网已有 Organization schema，只增量合并 `sameAs` 与缺失字段，不覆盖原有标记。
