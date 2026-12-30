# claude-skills

### 지원사업 사업계획서, 쓰는 스킬과 보는 스킬을 한 번에.

Claude Code 플러그인 마켓플레이스입니다. 스킬 두 개를 명령 한 줄씩으로 설치합니다. 스킬 본문은 각 원 저장소에 있고, 이 저장소는 그 위치만 가리킵니다.

| 플러그인 | 하는 일 | 원 저장소 |
| :- | :- | :- |
| `oh-my-jiwon` | 「지원사업 처음이에요」 한 마디로 시작하는 사업계획서 마법사. 질문에 답하면 칸별 문안까지, 없는 사실은 지어내지 않고 빈칸으로 남깁니다. | [SaintEvilKim/oh-my-jiwon](https://github.com/SaintEvilKim/oh-my-jiwon) |
| `business-plan-reviewer` | 사업계획서, 내기 전에 심사위원 눈으로. 평가항목 대조부터 예상 질문까지, 근거 없는 점수는 매기지 않습니다. | [SaintEvilKim/business-plan-reviewer](https://github.com/SaintEvilKim/business-plan-reviewer) |

쓰기는 `oh-my-jiwon`, 내기 전 점검은 `business-plan-reviewer`로 나눠 씁니다.

## 실행 예제: 1인 케이크 가게

> 사장님과 답변은 가상이고, 2~4번의 인용은 두 스킬이 실제로 출력한 문장입니다. 2026년 12월 29일에 한 번 실행한 결과라서 다시 실행하면 내용이 달라질 수 있습니다.

<img src="examples/cake-shop/problem-vs-goal.png" alt="가상 사례. 문제: 손님이 채팅 중간에 케이크 문구를 말했는데, 제작할 때 대화를 위로 올려 찾다가 놓쳐서 문구 없이 케이크를 만든 적이 있습니다. 목표: 문구를 묻지 않고 지나가는 일을 막는 것이 목표입니다. 자막: 손님은 이미 말했는데요." width="100%">

### 1. 처음 입력한 말

> 지원사업 처음이에요. 케이크 주문을 채팅으로 받다 보니 가끔 문구를 빠뜨려요. 손님이 직접 주문서를 작성하는 서비스를 만들고 싶어요.

### 2. `oh-my-jiwon`이 쓴 문안

질문 24개에 답하자 신청서 네 칸의 문안이 나왔습니다. 그중 두 문장입니다.

**문제 인식**

> 손님이 채팅 중간에 케이크 문구를 말했는데, 제작할 때 대화를 위로 올려 찾다가 놓쳐서 문구 없이 케이크를 만든 적이 있습니다.

**실현 가능성**

> 문구를 묻지 않고 지나가는 일을 막는 것이 목표입니다.

월 이용료나 외주비처럼 답하지 못한 내용은 지어내지 않고 `[빈칸: 가격]`처럼 남겼습니다. 이런 빈칸이 모두 6곳입니다.

### 3. `business-plan-reviewer`가 찾은 허점

문안 파일을 새 대화에 넣고 “이 사업계획서를 심사위원 관점에서 검토해 주세요.”라고만 요청했습니다.

> **문제와 해결 목표가 다릅니다.** 문제 인식의 사고는 손님이 문구를 **말했는데** 사장님이 찾다가 놓친 일입니다. 실현 가능성의 목표는 "문구를 **묻지 않고** 지나가는 일"을 막는 것입니다.

### 4. 검토 스킬이 제안한 수정안

| 수정 전 | 수정 후 |
|---|---|
| 문구를 묻지 않고 지나가는 일을 막는 것이 목표입니다. | 대화를 올려 찾다가 문구를 놓치는 일을 막는 것이 목표입니다. |

수정안 중 목표 문장만 옮겼습니다. 문구 칸을 비우면 주문이 끝나지 않게 하는 기능은 수정안에도 그대로 있습니다.

작성할 때 답하지 못한 질문은 심사위원 역할의 스킬도 다시 물었습니다.

> 무료 설문 양식 대신 왜 돈을 내나요?

이 답과 빈칸 6곳은 신청자가 직접 채워야 합니다.

실제 출력 원문: [작성 대화](examples/cake-shop/1-write-log.md) · [사실 장부](examples/cake-shop/2-fact-ledger.md) · [칸별 문안](examples/cake-shop/3-draft.md) · [검토 대화](examples/cake-shop/4-review-log.md)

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
