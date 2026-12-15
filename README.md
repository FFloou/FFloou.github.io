# Last Update: 2025-05-12 10:01


===validate_config.sh===
#!/bin/sh
# 병합된 config.toml 검증: 같은 범위의 중복 키, 중복 [섹션] 이 있으면 실패(exit 1)
# 사용법: sh validate_config.sh <config.toml>
set -eu

FILE="${1:?사용법: $0 <config.toml>}"

awk '
  { sub(/\r$/, ""); l = $0; sub(/^[ \t]+/, "", l) }

  # [[배열]] : 나올 때마다 새 범위
  l ~ /^\[\[/ { n = l; gsub(/^\[\[[ \t]*|[ \t]*\]\].*$/, "", n); arr[n] = 1; scope++; next }

  # [섹션] : [[runners]] 아래 [runners.docker] 같은 하위 테이블 말고는 한 번만 허용
  l ~ /^\[/   { n = l; gsub(/^\[[ \t]*|[ \t]*\].*$/, "", n); scope++
                sub_ = 0; for (a in arr) if (index(n, a ".") == 1) sub_ = 1
                if (!sub_ && (n in tbl)) { print FNR ": 섹션 [" n "] 중복 (" tbl[n] "번째 줄)"; bad = 1 }
                tbl[n] = FNR; next }

  # key = value : 같은 범위 안에서 한 번만 허용
  l ~ /^[A-Za-z0-9_."-]+[ \t]*=/ {
                k = l; sub(/[ \t]*=.*/, "", k)
                if ((scope, k) in seen) { print FNR ": 키 \x27" k "\x27 중복 (" seen[scope, k] "번째 줄)"; bad = 1 }
                seen[scope, k] = FNR }

  END { if (bad) { print "검증 실패: " FILENAME; exit 1 } print "검증 통과: " FILENAME }
' "$FILE"



===merge_config.sh===
#!/bin/sh
# 팀별 *config.toml 을 하나의 config.toml 로 합침
#   <소스폴더>/global.config.toml : 전체 설정(concurrent, [session_server] 등) -> 그대로 사용
#   나머지 *config.toml (팀 파일)   : [[runners]] 블록(하위 [runners.xxx] 포함)만 가져옴
# 사용법: sh merge_config.sh <소스폴더> <출력파일>   (또는 CONFIG_SRC_DIR / CONFIG_OUT_PATH)
set -eu

SRC_DIR="${1:-${CONFIG_SRC_DIR:?소스 폴더를 지정하세요}}"
OUT_PATH="${2:-${CONFIG_OUT_PATH:?출력 파일을 지정하세요}}"
GLOBAL="$SRC_DIR/global.config.toml"

[ -f "$GLOBAL" ] || { echo "전체 설정 파일이 없습니다: $GLOBAL" >&2; exit 1; }

mkdir -p "$(dirname "$OUT_PATH")"
out_abs="$(cd "$(dirname "$OUT_PATH")" && pwd)/$(basename "$OUT_PATH")"

# 팀 파일 목록 (global 파일과 출력 파일 자신은 제외)
set --
for f in $(find "$SRC_DIR" -type f -name '*config.toml' | LC_ALL=C sort); do
  [ "$(basename "$f")" = "global.config.toml" ] && continue
  [ "$(cd "$(dirname "$f")" && pwd)/$(basename "$f")" = "$out_abs" ] || set -- "$@" "$f"
done
[ $# -gt 0 ] || { echo "팀 *config.toml 파일이 없습니다: $SRC_DIR" >&2; exit 1; }

{
  echo "# 자동 생성 파일입니다. 직접 수정하지 마세요."
  echo
  echo "# ===== global: $GLOBAL ====="
  sed 's/\r$//' "$GLOBAL"
  # 팀 파일: [[runners]] 부터 다음 '러너가 아닌 섹션' 전까지만 출력
  awk '
    FNR == 1                                              { keep = 0; print "\n# ===== from: " FILENAME " =====" }
                                                          { sub(/\r$/, "") }
    /^[ \t]*\[\[[ \t]*runners[ \t]*\]\]/                  { keep = 1 }
    /^[ \t]*\[/ && !/^[ \t]*\[\[?[ \t]*runners[] \t.]/    { keep = 0 }
    keep
  ' "$@"
} > "$OUT_PATH.tmp"

mv "$OUT_PATH.tmp" "$OUT_PATH"
echo "완료: global + 팀 파일 $# 개 -> $OUT_PATH"
