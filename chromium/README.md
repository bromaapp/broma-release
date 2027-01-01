# Broma Chromium

Release notes for **Broma Chromium**, the browser engine used by Broma. Its
builds are the `chromium-v<chromium-version>-<build>` releases of this
repository. There is nothing to install by hand: Broma downloads the engine
a profile needs and offers each upgrade.

Assets are named `broma-chromium-v<chromium-version>-<build>-win-x64.zip`. The
archive is flat: `chrome.exe` sits at its root, with no wrapper directory.

The build number increments when the patch set changes but the underlying
Chromium version does not. Broma knows a build by its version without the
`chromium-` prefix, for example `v151.0.7922.175-5`, and the notes below
are headed the same way.

## Release notes

What each engine build changes, newest first. Broma shows these notes when
it offers to upgrade a profile's engine, in English or Vietnamese.

### v152.0.7977.85-4 — 2027-01-01

**English**

- Ready for the next version of Broma, where each new profile draws text and emoji on a canvas in its own slightly different way. What a website reads back is exactly what was drawn.
- The profiles you already have keep the canvas fingerprint they have now.

**Tiếng Việt**

- Sẵn sàng cho phiên bản Broma kế tiếp: mỗi profile mới tự vẽ chữ và emoji trên canvas hơi khác nhau. Thứ trang web đọc được đúng là thứ đã vẽ ra.
- Các profile bạn đang có giữ nguyên vân tay canvas như hiện tại.

### v152.0.7977.85-3 — 2026-12-31

**English**

- Ready for the next version of Broma, where a profile's canvas no longer changes when a page copies it and reads the copy back. BrowserScan then no longer reports the canvas as tampered with.
- The profiles you already have keep the canvas fingerprint they have now.

**Tiếng Việt**

- Sẵn sàng cho phiên bản Broma kế tiếp: canvas của profile không còn bị thay đổi khi trang web chép nó rồi đọc lại bản chép, nên BrowserScan không còn báo canvas đã bị sửa.
- Các profile bạn đang có giữ nguyên fingerprint canvas như hiện tại.

### v152.0.7977.85-2 — 2026-12-31

**English**

- Ready for the next version of Broma, where each new profile gets its own memory and CPU thread count.
- The profiles you already have keep the fingerprint they have now.

**Tiếng Việt**

- Sẵn sàng cho phiên bản Broma kế tiếp: mỗi profile mới sẽ có RAM và số luồng CPU riêng.
- Các profile bạn đang có giữ nguyên fingerprint như hiện tại.

### v152.0.7977.85-1 — 2026-12-23

**English**

- Now based on Chromium 152 (152.0.7977.85), with the security and stability fixes Chromium has shipped since version 151.
- Fingerprint protection, extensions and profile sync work the same as before.

**Tiếng Việt**

- Nâng lên Chromium 152 (152.0.7977.85), kèm các bản sửa lỗi bảo mật và độ ổn định mà Chromium đã phát hành từ bản 151.
- Chống fingerprint, tiện ích và đồng bộ profile vẫn hoạt động như trước.

### v151.0.7922.175-6 — 2026-12-18

**English**

- The first time a synced profile opens on another computer, its extensions now run their startup routines as they should, instead of sometimes skipping them until the next launch.

**Tiếng Việt**

- Lần đầu mở một profile đã đồng bộ trên máy khác, tiện ích giờ chạy các bước khởi động như bình thường, không còn có lúc bỏ qua cho tới lần mở sau.

### v151.0.7922.175-5 — 2026-10-31

**English**

- Opening a profile no longer makes its extensions act as if they were just installed. Extensions that show a welcome or help page now do so once, the first time they are added to a profile, not on every launch.
- Extensions now keep their scheduled tasks, context menus and registered scripts between launches, and their startup routines run each time a profile opens.
- An updated extension now knows it was updated, instead of starting over as a new install.

**Tiếng Việt**

- Mở profile không còn khiến tiện ích hành xử như vừa được cài. Tiện ích có trang chào hoặc trang hướng dẫn giờ chỉ mở trang đó một lần, khi mới thêm vào profile, không mở lại ở mỗi lần mở profile.
- Tiện ích giờ giữ được tác vụ đã hẹn, menu chuột phải và script đã đăng ký giữa các lần mở, và các bước khởi động của tiện ích chạy mỗi khi mở profile.
- Tiện ích được cập nhật giờ nhận biết đó là bản cập nhật, không bắt đầu lại như mới cài.

### v151.0.7922.175-4 — 2026-10-15

**English**

- New icon: an orange circle with a white chrysanthemum, so profile windows are easy to tell apart from Broma App on the taskbar.

**Tiếng Việt**

- Biểu tượng mới: hình tròn cam với bông hoa cúc trắng, để cửa sổ profile dễ phân biệt với Broma App trên thanh taskbar.

### v151.0.7922.175-3 — 2026-10-09

**English**

- Site settings and preferences that Chromium protects now travel with a synced profile to another computer instead of being reset there.

**Tiếng Việt**

- Cài đặt trang và các tùy chọn được Chromium bảo vệ giờ đi theo profile đồng bộ sang máy khác, không còn bị đặt lại ở máy đó.

### v151.0.7922.175-2 — 2026-10-07

**English**

- The "Google API keys are missing" bar no longer appears on a profile's first tab.

**Tiếng Việt**

- Thanh thông báo "Google API keys are missing" không còn hiện ở tab đầu tiên của profile.

### v151.0.7922.175-1 — 2026-09-10

**English**

- First Broma Chromium build, on Chromium 151.

**Tiếng Việt**

- Bản Broma Chromium đầu tiên, dựa trên Chromium 151.
