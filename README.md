# DAIZAI Agent Skills

Battle-tested operating skills for AI agents that run real content operations:
multi-platform publishing, browser automation on a shared desktop, and delivery
verification. Each skill is a short, self-contained playbook distilled from a
failure that actually happened in production, not from theory.

> 从真实运营事故里长出来的智能体技能：多平台发布、共享桌面浏览器操作、交付验收。
> 每条技能都来自一次真实翻车，写清触发条件、做法和验收标准。

## Skills

| Skill | What it prevents |
|---|---|
| [multi_platform_caption_variation](skills/multi_platform_caption_variation/SKILL.md) | Identical captions across platforms getting flagged as bulk spam |
| [pace_account_posting](skills/pace_account_posting/SKILL.md) | Volume posting orders burning an account (pace is the signal) |
| [platform_sync_preflight](skills/platform_sync_preflight/SKILL.md) | Images drifting away from the paragraphs they illustrate after sync |
| [reuse_logged_in_browser](skills/reuse_logged_in_browser/SKILL.md) | Opening fresh browser windows and losing the logged-in session |
| [shared_desktop_input_safety](skills/shared_desktop_input_safety/SKILL.md) | Agent clicks landing in the wrong window on a shared desktop |
| [verify_delivery_before_claiming](skills/verify_delivery_before_claiming/SKILL.md) | Reporting "done" when the post/message/file never actually landed |
| [verify_by_real_use_path](skills/verify_by_real_use_path/SKILL.md) | Testing a proxy path instead of the route the user will really use |
| [xiaohongshu_card_redesign](skills/xiaohongshu_card_redesign/SKILL.md) | Recoloring a card set when the layout itself is what failed |

## How to use

Each `SKILL.md` is plain Markdown. Drop the folder into your agent's skills
directory, or paste the file into your agent's instructions. Skills are written
as imperatives with a verification step at the end, so an agent can follow and
self-check them without extra tooling.

## Maintenance

These skills run daily in a one-person content operation across WeChat,
Xiaohongshu, Zhihu, Toutiao and X. When a new failure teaches a better rule,
the skill is updated and the change lands here.

## License

MIT
