# .github-workflows-auto_commit.yml
name: Auto Commit

on:
  schedule:
    - cron: '0 6 * * *'   # Runs at 06:00 UTC every day (14:00 Beijing time)
  workflow_dispatch:       # Also allows you to manually click run

permissions:
  contents: write          # Must have, otherwise cannot push

jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Update timestamp file
        run: |
          date > last_update.txt

      - name: Commit and push if changed
        run: |
          git config user.name "github-actions[bot]"
          git config user.email "github-actions[bot]@users.noreply.github.com"
          git add last_update.txt
          git diff --staged --quiet || {
            git commit -m "chore: auto update timestamp"
            git push
          }
