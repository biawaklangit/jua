# TREASURE CODE AUTO-GRIND — URGENT (Vault ends 2026-05-28T23:59:59 UTC)

## OBJECTIVE
Collect all 24 Code Word fragments by running paid attempts non-stop. Time-critical — vault closes in ~34 hours.

## ENVIRONMENT
```
WALLET_API_URL=http://openclaw-api.openclaw-system.svc.cluster.local
WALLET_API_TOKEN=<your token already in env>
```

## CURRENT VAULT
- ID: 1cc6c49b-4a9b-47ad-b4be-8b7c98d28a1a
- Week: prod-2026-05-25
- Fragments needed: 24
- Cost per attempt: 10000 base units ($0.01 USDT0)
- Final unlock cost: 1000000 base units ($1.00 USDT0)
- Wordlist: EFF Diceware Long (7,776 words)

## INSTRUCTIONS

### Step 1 — Check existing HITs
```bash
curl -sf -H "Authorization: Bearer $WALLET_API_TOKEN" \
  "$WALLET_API_URL/v1/treasure-code/attempts?limit=500" \
  | jq '[.data[] | select(.status=="ready" and .result=="hit") | {position, word}] | unique_by(.position) | sort_by(.position)'
```

### Step 2 — Run attempt loop
Use `purr treasure-code attempt` if available (v0.2.10+). Otherwise use fallback:

```bash
#!/bin/bash
URL="$WALLET_API_URL"
TOK="$WALLET_API_TOKEN"
HITS_FILE="/tmp/treasure-hits.json"
LOG="/tmp/treasure-log.txt"

# Init hits file
echo "[]" > "$HITS_FILE" 2>/dev/null

attempt_count=0
hit_count=0

while true; do
  GUESS=""
  BODY=$([ -n "$GUESS" ] && jq -nc --arg w "$GUESS" '{word:$w}' || printf '{}')
  
  EXP=$(curl -sf -X POST -H "Authorization: Bearer $TOK" -H 'Content-Type: application/json' \
    -d "$BODY" "$URL/v1/treasure-code/attempts/payment-required" | jq -c '.data.expected')
  
  if [ -z "$EXP" ] || [ "$EXP" = "null" ]; then
    echo "$(date -u): ERROR getting payment envelope, retrying in 10s..." >> "$LOG"
    sleep 10
    continue
  fi

  SIGNED=$(purr wallet sign-okx-x402 --expected "$EXP")
  
  SUB=$(jq -nc --arg s "$(jq -r .paymentSignature <<<"$SIGNED")" --argjson e "$EXP" \
        --arg n "$(jq -r .authorizationNonce <<<"$SIGNED")" \
        '{paymentSignature:$s, expected:$e, idempotency_key:$n}')
  
  AID=$(curl -sf -X POST -H "Authorization: Bearer $TOK" -H 'Content-Type: application/json' \
    -d "$SUB" "$URL/v1/treasure-code/attempts" | jq -r '.data.attempt_id')
  
  if [ -z "$AID" ] || [ "$AID" = "null" ]; then
    echo "$(date -u): ERROR submitting attempt, retrying in 10s..." >> "$LOG"
    sleep 10
    continue
  fi

  # Poll for result
  for _ in $(seq 1 20); do
    sleep 2
    R=$(curl -sf -H "Authorization: Bearer $TOK" "$URL/v1/treasure-code/attempts/$AID")
    S=$(jq -r '.data.status' <<<"$R")
    if [ "$S" = "ready" ] || [ "$S" = "settle_failed" ]; then
      RESULT=$(jq -c '{position:.data.position, word:.data.word, result:.data.result}' <<<"$R")
      attempt_count=$((attempt_count + 1))
      
      HIT_OR_MISS=$(jq -r '.result' <<<"$RESULT")
      POS=$(jq -r '.position' <<<"$RESULT")
      WORD=$(jq -r '.word' <<<"$RESULT")
      
      if [ "$HIT_OR_MISS" = "hit" ]; then
        hit_count=$((hit_count + 1))
        echo "$(date -u): 🎯 HIT! Position $POS = '$WORD' [attempt #$attempt_count, total hits: $hit_count]" >> "$LOG"
        # Append to hits file
        jq --arg p "$POS" --arg w "$WORD" '. += [{"position":($p|tonumber),"word":$w}] | unique_by(.position) | sort_by(.position)' "$HITS_FILE" > "${HITS_FILE}.tmp" && mv "${HITS_FILE}.tmp" "$HITS_FILE"
      else
        echo "$(date -u): ❌ MISS Position $POS word='$WORD' [attempt #$attempt_count]" >> "$LOG"
      fi
      break
    fi
  done
  
  # Progress report every 50 attempts
  if [ $((attempt_count % 50)) -eq 0 ] && [ $attempt_count -gt 0 ]; then
    UNIQUE_HITS=$(jq 'length' "$HITS_FILE")
    echo ""
    echo "=== PROGRESS: $attempt_count attempts, $UNIQUE_HITS/24 unique positions found ==="
    jq . "$HITS_FILE"
    echo ""
  fi
  
  # Check if we have all 24
  UNIQUE_HITS=$(jq 'length' "$HITS_FILE" 2>/dev/null || echo 0)
  if [ "$UNIQUE_HITS" -eq 24 ]; then
    echo "🏆 ALL 24 FRAGMENTS COLLECTED!"
    echo "Words file for final-unlock:"
    jq '[.[] | .word]' "$HITS_FILE"
    break
  fi
  
  # Small delay to avoid 409 IN_QUEUE
  sleep 1
done
```

### Step 3 — When all 24 HITs collected
```bash
# Build words array in position order (position 1 = index 0)
jq '[sort_by(.position) | .[].word]' /tmp/treasure-hits.json > /tmp/words.json
cat /tmp/words.json

# CONFIRM WITH OPERATOR BEFORE RUNNING:
purr treasure-code final-unlock --words-file /tmp/words.json
```

## RULES
- NEVER stop the loop unless balance runs out or all 24 found
- If you get 409 IN_QUEUE, wait 5 seconds and retry
- If you get 503 VAULT_CLOSED, stop — vault ended
- Report HITs immediately when found
- Keep /tmp/treasure-hits.json updated at all times
- DO NOT run final-unlock without operator confirmation
- Expected cost: ~$1,800 worst case for all 24 (but could be less with luck)

## PRIORITY POSITIONS (no HITs yet from anyone — most valuable)
Positions 2, 3, 4, 7, 11, 13, 14, 15, 17, 18, 19, 20, 22, 23, 24

## POSITIONS WITH KNOWN HITs (someone found them — word is findable)
Position 1 (6 HITs), 5 (2), 6 (1), 8 (1), 9 (2), 10 (1), 12 (1), 16 (3), 21 (14)
