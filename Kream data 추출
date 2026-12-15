from pathlib import Path
import re
import pandas as pd
from playwright.sync_api import sync_playwright

CDP_URL = "http://localhost:9222"
MAX_SCROLLS = 10000     # 실질적으로 횟수 제한을 없앰
SCROLL_WAIT_MS = 500
MAX_ROWS = None         # 건수 제한 없음(무한대처럼 끝까지 수집)

PRICE_RE = re.compile(r"[\d,]+원")
DATE_RE = re.compile(r"(\d+\s*(초|분|시간|일|주|개월)\s*전|\d{2}/\d{2}/\d{2})")
OPTION_RE = re.compile(r"^(W?\d{2,3}(\.\d)?|XL|XXL|L|M|S|XS|FREE|F)$", re.IGNORECASE)


def extract_from_panel_js(page) -> list[dict]:
    """패널/페이지 내부의 행 단위 요소에서 옵션, 거래가, 거래일을 순서대로 추출합니다."""
    raw_items = page.evaluate(
        """() => {
            const results = [];
            const candidates = document.querySelectorAll("div, tr, li");
            for (const el of candidates) {
                const rect = el.getBoundingClientRect();
                if (rect.height <= 0 || rect.height > 120 || rect.width < 150) continue;

                const txt = (el.innerText || "").trim();
                if (!txt || txt.length > 120) continue;

                const hasSmallerSameTextChild = [...el.children].some(
                    (child) => (child.innerText || "").trim() === txt
                );
                if (hasSmallerSameTextChild) continue;

                results.push(txt);
            }
            return results;
        }"""
    )

    parsed_list = []

    for raw in raw_items:
        tokens = [t.strip() for t in re.split(r"[\t\n]+", raw) if t.strip()]
        joined = " ".join(tokens)

        price_m = PRICE_RE.search(joined)
        date_m = DATE_RE.search(joined)
        if not price_m or not date_m:
            continue

        price = price_m.group(0)
        trade_date = date_m.group(0)

        option = ""
        for t in tokens:
            if OPTION_RE.match(t):
                option = t
                break

        if not option:
            for t in tokens:
                if t == price or t == trade_date:
                    continue
                if PRICE_RE.search(t) or DATE_RE.search(t):
                    continue
                if t in {"옵션", "거래가", "거래일", "체결 거래", "판매 입찰", "구매 입찰"}:
                    continue
                option = t
                break

        parsed_list.append(
            {
                "옵션": option,
                "거래가": price,
                "거래일": trade_date,
            }
        )

    return parsed_list


def scroll_trade_panel_js(page) -> bool:
    """거래 및 입찰 내역 패널 내부의 스크롤 가능한 컨테이너를 아래로 내립니다."""
    return page.evaluate(
        """() => {
            const els = [...document.querySelectorAll("div, section, aside")];
            // 세로 스크롤이 가능하고 오른쪽 패널 영역에 있는 요소 우선 탐색
            const scrollable = els.filter((el) => {
                const style = window.getComputedStyle(el);
                const canScrollY =
                    (style.overflowY === "auto" || style.overflowY === "scroll") &&
                    el.scrollHeight > el.clientHeight + 50;
                const rect = el.getBoundingClientRect();
                return canScrollY && rect.width > 200 && rect.height > 200;
            });

            if (scrollable.length === 0) return false;

            // 가장 오른쪽 또는 가장 큰 스크롤 영역 선택
            scrollable.sort((a, b) => b.getBoundingClientRect().left - a.getBoundingClientRect().left);
            const target = scrollable[0];
            const prevTop = target.scrollTop;
            target.scrollTop += 900;
            return target.scrollTop !== prevTop;
        }"""
    )


def scrape_open_page() -> pd.DataFrame:
    rows = []

    with sync_playwright() as p:
        browser = p.chromium.connect_over_cdp(CDP_URL)
        context = browser.contexts[0]

        target_page = None
        for pg in context.pages:
            if "kream.co.kr" in pg.url:
                target_page = pg
                break
        if target_page is None:
            target_page = context.pages[0]

        print(f"연결된 페이지: {target_page.url}")

        # 직전 스냅샷(화면 기준 행 목록)과 비교해 새로 내려온 부분만 이어 붙이기
        prev_snapshot = []
        stagnant = 0

        for _ in range(MAX_SCROLLS + 1):
            if MAX_ROWS and len(rows) >= MAX_ROWS:
                break

            curr_snapshot = extract_from_panel_js(target_page)

            if not prev_snapshot:
                for item in curr_snapshot:
                    rows.append({"페이지URL": target_page.url, **item})
                    if MAX_ROWS and len(rows) >= MAX_ROWS:
                        break
            else:
                # 이전 스냅샷의 마지막 항목이 현재 스냅샷 어디에 있는지 찾아 그 뒤부터 추가
                overlap_idx = -1
                last_item = prev_snapshot[-1]
                for idx in range(len(curr_snapshot) - 1, -1, -1):
                    if curr_snapshot[idx] == last_item:
                        overlap_idx = idx
                        break

                new_items = (
                    curr_snapshot[overlap_idx + 1 :]
                    if overlap_idx != -1
                    else [x for x in curr_snapshot if x not in prev_snapshot]
                )

                added = 0
                for item in new_items:
                    rows.append({"페이지URL": target_page.url, **item})
                    added += 1
                    if MAX_ROWS and len(rows) >= MAX_ROWS:
                        break

                if added == 0:
                    stagnant += 1
                else:
                    stagnant = 0

            prev_snapshot = curr_snapshot
            if stagnant >= 4:
                break

            moved = scroll_trade_panel_js(target_page)
            if not moved:
                target_page.mouse.move(1150, 700)
                target_page.mouse.wheel(0, 1200)

            target_page.wait_for_timeout(SCROLL_WAIT_MS)

    return pd.DataFrame(rows)


if __name__ == "__main__":
    df = scrape_open_page()
    if df.empty:
        print("추출된 체결 거래 데이터가 없습니다.")
    else:
        output_file = Path(__file__).resolve().parent / "아디다스_삼바_kream_체결거래.xlsx"
        df.to_excel(output_file, index=False)
        print(f"저장 완료: {output_file} (총 {len(df)}건)")
