# 天穹发射场 FPS 联机服务端

零依赖 Node 服务端（含权威对局逻辑与 AI）。在 Render 上以 Blueprint 部署：
New + → Blueprint → 选择本仓库 → Apply。
部署完成后把 Render 给的 https 地址填进游戏大厅“服务器”栏即可联机。

> server.mjs 由 server.b64（gzip+base64）在构建时解码还原，改代码请重新生成 server.b64。
