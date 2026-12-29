# Montage Page template (old-money beat-cut reels)

New Page in 3 minutes:
1. Click "Use this template" > create a new PUBLIC repository (name: <page>-reels).
2. Edit page.json: name, page_id, slots (minutes 07, 22, 37 or 52; offset from other Pages), clip_folder.
3. Edit reel_lines.txt and reel_caption.txt if this Page needs its own text.
4. In Meta Business settings, assign the new Page to the System User (META_TOKEN covers it then).
5. Actions > Reels > Run workflow > mode test. Check reel_test/.
6. Change reels_live.txt to yes. Done.

Secrets come from the GitHub Organization (META_TOKEN, GOOGLE_SERVICE_ACCOUNT). Outside an organization,
add them as repository secrets.
