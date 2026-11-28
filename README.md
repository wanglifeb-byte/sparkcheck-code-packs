# SparkCheck 309A — Updatable OESC / CEC Code Packs

## Public Raw URL (Built into App Default)

```
https://raw.githubusercontent.com/wanglifeb-byte/sparkcheck-code-packs/main/oesc_latest.json
```

> Hosted in the dedicated Public repo `wanglifeb-byte/sparkcheck-code-packs` so the main app source repository (`wanglifeb-byte/sparkcheck_309a`) stays **Private**.

## How to Publish an OESC 2027 / ESA Bulletin Update (No App Rebuild Needed)

1. Open `oesc_latest.json` directly in `wanglifeb-byte/sparkcheck-code-packs` on GitHub and click **Edit**.
2. Bump `"edition"` (e.g. `"OESC 2027"`), `"cecBasis"` (e.g. `"CEC CSA C22.1:27 (30th Ed.)"`), `"packVersion"` (e.g. `"2027.1"`), and `"effectiveDate"`.
3. Add any changed parameters in:
   - `"ampacityOverrides"`: e.g. `{"#6 AWG": {"cu60": 55, "cu75": 65, "cu90": 75}}`
   - `"table16Overrides"`: e.g. `{"100": {"cuAwg": "#8 AWG", "alAwg": "#6 AWG"}}`
   - `"residentialRules"`: Rule 8-200 demand factors / minimum floors
   - `"transformerRules"`: Rule 26-252 / 26-256 multipliers
   - `"clauseOverrides"`: ESA Bulletin / new edition clause notes shown in **规范 (Code Ref)**
4. Commit to `main`. In SparkCheck 309A, go to **设置 → OESC / CEC 规范数据包 → 在线拉取更新**.
