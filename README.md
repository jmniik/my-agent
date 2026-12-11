# my-agent

인스타 코디 대체품 계정 작업을 **게시 직전까지** 해주는 Claude Code 에이전트.

| 넣는 것 | 나오는 것 |
|---|---|
| 인스타 계정, 코디 사진 1장 | 대체품 링크 목록, 캐러셀 카드(1080×1440), 슬라이드별 멘트 |

## 쓰는 법
이 폴더를 Claude Code로 열고 사진을 첨부해서:

```
/dup3closet @dup3closet
```

## 구성
| 파일 | 역할 |
|---|---|
| `.claude/skills/dup3closet/SKILL.md` | 전체 진행 (아이템 고르기 → 검색 → 4개 고르기 → 카드·멘트) |
| `.claude/agents/shop-searcher.md` | 쇼핑몰 1곳 검색. 4곳 동시에 띄움 |

게시는 하지 않는다. 결과물은 `posts/` (git에 안 올라감).
