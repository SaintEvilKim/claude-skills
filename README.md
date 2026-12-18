# claude-skills

### 지원사업 사업계획서, 쓰는 스킬과 보는 스킬을 한 번에.

Claude Code 플러그인 마켓플레이스입니다. 스킬 두 개를 명령 한 줄씩으로 설치합니다. 스킬 본문은 각 원 저장소에 있고, 이 저장소는 그 위치만 가리킵니다.

| 플러그인 | 하는 일 | 원 저장소 |
| :- | :- | :- |
| `oh-my-jiwon` | 「지원사업 처음이에요」 한 마디로 시작하는 사업계획서 마법사. 질문에 답하면 칸별 문안까지, 없는 사실은 지어내지 않고 빈칸으로 남깁니다. | [SaintEvilKim/oh-my-jiwon](https://github.com/SaintEvilKim/oh-my-jiwon) |
| `business-plan-reviewer` | 사업계획서, 내기 전에 심사위원 눈으로. 평가항목 대조부터 예상 질문까지, 근거 없는 점수는 매기지 않습니다. | [SaintEvilKim/business-plan-reviewer](https://github.com/SaintEvilKim/business-plan-reviewer) |

쓰기는 `oh-my-jiwon`, 내기 전 점검은 `business-plan-reviewer`로 나눠 씁니다.

## 🚀 설치

Claude Code 안에서 마켓플레이스를 한 번 추가합니다.

```
/plugin marketplace add SaintEvilKim/claude-skills
```

그다음 필요한 스킬을 설치합니다.

```
/plugin install oh-my-jiwon@saintevilkim-skills
/plugin install business-plan-reviewer@saintevilkim-skills
```

터미널에서는 같은 일을 `claude plugin marketplace add SaintEvilKim/claude-skills`, `claude plugin install oh-my-jiwon@saintevilkim-skills`로 합니다. 설치 뒤 Claude Code를 다시 시작하거나 `/reload-plugins`를 실행합니다.

- 플러그인 스킬은 이름 앞에 플러그인 이름이 붙습니다(예: `/oh-my-jiwon:oh-my-jiwon`). 평소처럼 「지원사업 처음이에요」, 「이 사업계획서 심사위원처럼 검토해줘」라고 말해도 됩니다.
- 각 원 저장소의 `python install.py`로 이미 설치했다면 둘 중 하나만 쓰십시오. 같은 스킬이 두 번 실립니다.
- 업데이트: `/plugin marketplace update saintevilkim-skills`
- 지우기: `/plugin uninstall oh-my-jiwon@saintevilkim-skills`

claude.ai에서 쓰는 방법과 자세한 기능 설명은 각 원 저장소 README에 있습니다.

## 📄 라이선스

MIT. 각 스킬의 라이선스는 원 저장소를 따릅니다(둘 다 MIT).

---

## English

A Claude Code plugin marketplace with two Korean-language skills for government grant business plans: `oh-my-jiwon` (an interview-style drafting wizard that leaves unknown facts blank instead of inventing them) and `business-plan-reviewer` (a reviewer that checks a plan against the call's evaluation criteria without making up scores).

```
/plugin marketplace add SaintEvilKim/claude-skills
/plugin install oh-my-jiwon@saintevilkim-skills
/plugin install business-plan-reviewer@saintevilkim-skills
```

Each plugin is fetched from its own repository; this repo only holds the catalog. MIT licensed.
