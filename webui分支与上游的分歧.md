https://github.com/PikuZheng/smartdns-webui

|文件|分歧原因|
|-----------|--------------|
|public/assets/error-401.png|删除，减少编译体积|
|public/assets/error-404.png|删除，减少编译体积|
|public/assets/error-500.png|删除，减少编译体积|
|src/styles/global.css|减少编译体积|
|src/components/dashboard/clients/clients-table.tsx|调整默认列宽；调整默认行间距；纠正日期列筛选和排序；禁用https下点击复制|
|src/components/dashboard/overview/cached-domains-dialog.tsx|在域名列显示完整时不要出现tootip|
|src/components/dashboard/overview/top-clients.tsx<br>src/components/dashboard/overview/top-domain.tsx|调整默认行间距|
|src/components/dashboard/query-log/query-log-table.tsx|调整默认列宽；调整默认行间距；增加按钮允许隐藏默认值；在域名列显示完整时不要出现tootip；禁用https下点击复制；禁用不支持的列筛选器；增加新的列筛选器；调整日期筛选器精确到分钟|
|src/lib/backend/server.ts|增加新的列筛选器|
|src/components/dashboard/upstream-servers/upstream-servers-table.tsx|调整默认列宽；调整默认行间距；禁用https下点击复制|
|public/assets/*.png<br>public/manifest.webmanifest<br>public/sw.js<br>src/app/layout.tsx<br>src/components/core/providers.tsx<br>src/components/core/sw-registrar.tsx|PWA 应用需要|

