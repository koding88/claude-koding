# Áp cấu hình của repo vào máy

Chép `CLAUDE.md`, `skills/` và `commands/` vào `~/.claude`, là thư mục cấu hình chung mà Claude Code đọc cho mọi dự án. Sau đó mở phiên Claude Code mới.

## Phần nào đi đâu

![CLAUDE.md, skills và commands được chép vào ~/.claude; README.md và docs không được chép](images/01-repo-vao-may.svg)

| Trong repo | Dùng để làm gì |
| --- | --- |
| `CLAUDE.md` | Quy tắc chung, Claude đọc ở đầu mỗi phiên |
| `skills/` | Mỗi skill là một bộ hướng dẫn cho một loại việc, Claude nạp khi cần |
| `commands/` | Mỗi file là một lệnh gõ tay, ví dụ `/ao-giac-check` |

## Vì sao phải chép lại

Bản trên máy là bản sao, không nối với repo. Giống như in một tờ nội quy ra dán tường: sửa file gốc thì tờ trên tường vẫn như cũ, phải in lại.

![Quên chép thì máy vẫn dùng bản cũ; sao lưu rồi chép lại thì máy dùng bản mới](images/02-chep-lai.svg)

## Các bước

Chạy ở thư mục gốc của repo.

1. Sao lưu bản đang có trên máy:

   ```sh
   B=~/.claude/backups/before-claude-koding-$(date +%Y%m%d-%H%M%S)
   mkdir -p "$B"
   for p in CLAUDE.md skills commands; do
     if [ -e ~/.claude/$p ]; then cp -RL ~/.claude/$p "$B"/; fi
   done
   ```

2. Chép từ repo vào máy. Lệnh này ghi đè file trùng tên và giữ nguyên các skill khác của máy:

   ```sh
   git ls-files CLAUDE.md skills commands | while IFS= read -r f; do
     mkdir -p ~/.claude/"$(dirname "$f")"
     cp "$f" ~/.claude/"$f"
   done
   ```

3. So lại từng file. Không in ra gì nghĩa là đã khớp hết:

   ```sh
   git ls-files CLAUDE.md skills commands | while IFS= read -r f; do
     cmp "$f" ~/.claude/"$f"
   done
   ```

Muốn quay lại bản cũ, chép các file trong thư mục sao lưu ở bước 1 về `~/.claude`.
