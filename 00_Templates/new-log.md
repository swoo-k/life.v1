<%*
// 1. 사용자에게 제목을 입력받습니다.
let title = await tp.system.prompt("로그 제목을 입력하세요 (영문 권장, 공백은 -로)");
if (!title) title = tp.date.now("YYYY-MM-DD-HHmm"); // 입력 안 하면 날짜로 대체

// 2. 현재 파일 이름을 입력받은 제목으로 바꿉니다.
await tp.file.rename(`${title}`);

// 3. YAML과 본문 내용을 출력합니다.
-%>
---
type: # food, music, tennis, dev 중 선택
status: draft
platforms: [instagram, twitter, tiktok]
location: 
gps: []
tags: []
created_at: <% tp.date.now("YYYY-MM-DD HH:mm") %>
---

# Title: <% title %>

## 📝 Raw Log (Korean)
## 🖼️ Attachments
---
## 🛠 Technical Metadata
- Version: 1.0.0
- Commit_Msg: