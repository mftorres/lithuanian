# Žodžiai: Lithuanian trainer (offline, phone + computer)

## What's in this folder
| File | What it is |
|---|---|
| `index.html` | **The app.** Double-click to use it on a computer. |
| `lexicon.js` | Dictionary of 6,752 words: English meaning, noun plural + gender, adjective "more"/"most", verb present + past (irregular ones included), and a frequency rank (#1 = most used). |
| `words.txt` | Example of your own word list (one word per line). |
| `sw.js`, `manifest.webmanifest`, `icon*.png`, `icon.svg` | Make the app installable and fully offline on a phone. |
| `README.md` | This guide. |

Keep all files together in one folder. The app needs nothing else and no internet.

---

## 1. Start using it

**On a computer:** double-click `index.html` (Chrome, Edge or Firefox).

**On a phone:** phones won't run an app from a loose file, so put the folder online once (free), then install it:

1. Make a free account at **github.com** → **+** → **New repository** → name `lithuanian` → *Public* → Create.
2. **Add file → Upload files** → drag in **all files from this folder** → **Commit changes**.
3. Repository **Settings → Pages** → *Source: Deploy from a branch* → Branch `main`, folder `/ (root)` → **Save**.
4. After about a minute the app is at **`https://YOUR-GITHUB-NAME.github.io/lithuanian/`**.
5. Open that link on your phone:
   - **Android (Chrome):** ⋮ → **Add to Home screen / Install app**
   - **iPhone (Safari):** Share ⬆️ → **Add to Home Screen**
6. Open it once while online. From then on it works **with no internet**, like a normal app.

To update the app later, upload the changed files to the same repository again. Phones pick up the new version the next time they open it online.

---

## 2. Keep the same data on all devices (sync file)

Your word list, progress and study plan can live in **one private sync file** in your GitHub account (`zodziai-data.json`, plus `words.txt` you can edit by hand). Every device reads and writes it.

**One-time setup:**
1. github.com → your photo → **Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic)**.
2. Note "Žodžiai", choose an expiration, tick **only `gist`** → **Generate**, and copy the token (`ghp_…`).
3. In the app: **⚙️ Settings → Sync across devices** → paste the token → **Save & sync now**.
   - The first device **creates** the sync file.
   - On every other device paste the **same token**, and the app **finds** the file by itself.

**After that it's automatic:**
- The app syncs when it opens, a few seconds after you answer or change something, and when you leave the app.
- Offline? It keeps working and catches up next time you're online.
- If two devices practised the same word, the most recent answer wins. The newest word list and study plan win.
- **Edit your list from anywhere:** open gist.github.com (or the GitHub app), open the "Žodžiai — Lithuanian app sync" gist, and edit `words.txt`. The app picks it up on its next sync.

**Without GitHub:** ⚙️ Settings → **Download backup** on one device, then **Restore backup** on the other (the backup file contains everything).

> The token is stored only on your devices and can only read/write your gists. If a device is lost, delete the token on GitHub (same page as step 1) and make a new one.

---

## 3. Your own word list

Go to **📝 My word list**. You can:
- **Quick add:** type `šuo = dog` (or just `šuo`) → Add.
- **Edit the big box**, then **💾 Save list**.
- **📂 Import .txt** (replace or add to the end), or **⬇️ Download .txt**.
- Or edit `words.txt` in the sync gist (see above).

### Format: one word per line
```
pirkti                               ← in the dictionary: meaning + forms filled in automatically
eina                                 ← any form works: finds "eiti"
namas = house                        ← your own English meaning
eiti, eina, ėjo = to go              ← verb: infinitive, he/she present, he/she past
geras, geresnis, geriausias = good   ← adjective: base, more (than), the most
namas, namai = house                 ← noun: singular, plural
žalias = green (adj)                 ← tag the type if the word isn't in the dictionary
labas rytas = good morning           ← phrases are fine
# lines starting with # are notes
```
Tags: `(n)` noun · `(v)` verb · `(adj)` · `(adv)` · `(pron)` · `(prep)` · `(conj)` · `(num)` · `(phr)` phrase · `(m)`/`(f)` gender.

When a word isn't in the dictionary, the app guesses its forms and marks them **≈** so you can check. Guessed words are left out of the Forms drill. Words with no English meaning are listed at the top of *My word list* for you to fill in.

---

## 4. Choose what to study

**Home screen:**
- **Which words?** *Everything* · *My list* · *Top-25s* (25 core words of each word type) · *Most used* (dictionary words in your frequency tier).
- **Direction:** LT → EN, EN → LT, or Mixed.
- **Word types:** tap the coloured chips to turn types on/off.

**🎯 Study plan** (tweak it as you improve):
- **Frequency tier:** study dictionary words ranked e.g. **#1–250** first, then move to **#251–1000**, **#1001–2000** and so on. Use the preset buttons or type any range.
- **Words per type:** e.g. 10 verbs, 15 nouns, 5 adjectives at a time. The most frequent come first. Leave a box empty for "all". Your own list words are always included.
- **Skip mastered words:** once a word reaches level 5 it leaves your deck, and the next most frequent word takes its place, so your deck grows as you learn.

---

## 5. The games

| Game | How it works |
|---|---|
| 🃏 **Flashcards** | Tap the card to flip it. Then grade yourself: **Again** (forgot) · **Hard** · **Good** · **Easy**. Keyboard: space = flip, 1–4 = grade. |
| 🔗 **Match pairs** | 6 Lithuanian and 6 English words. Tap one, then its partner. Green = correct, red shake = wrong. |
| ✍️ **Write it** | Type the translation (Lithuanian letters are on the buttons under the box). ✓ correct · ≈ almost (spelling/diacritics) · ✗ wrong. After a correct answer, grade how hard it was. |
| ⚡ **Lightning quiz** | 10 questions, 10 seconds each, 4 choices. Keys 1–4 work. Shows the words you missed. |
| 🔤 **Letter scramble** | Rebuild the Lithuanian word from shuffled letters. Tap a placed letter to remove it. 💡 Hint reveals letters. |
| 🧩 **Forms drill** | Given one form, write another: present / past (verbs), more / most (adjectives), plural (nouns). |
| 📚 **All words** | Search everything; tap a word to see its forms and mark it 😣 Hard / 🤔 Medium / 🙂 Easy / 😎 Known. |

### How "difficult words appear more often" works
Every word has a **level 0–5** (the coloured dot): red = hard … green = known … blue = mastered.
- Wrong answer or **Again** → level 0: it comes back within a minute and is picked about 50× more often than a mastered word.
- **Hard** → one level down · **Good** → one level up · **Easy** → two levels up.
- Higher levels come back after 1 day, 3 days, 1 week, 3 weeks.

The bar on the home screen shows how many words are at each level.

---

## 6. Colours
- **Word types** use the Montessori grammar colours and symbols. Verb = red ●, noun = black ▲, adjective = dark blue ▴, adverb = orange •, pronoun = purple ▲, preposition = green ☾, conjunction = pink ▬, interjection = gold !, plus a few extra types. The same colour always means the same type, which helps memory.
- **Noun gender:** blue ♂ masculine, rose ♀ feminine.
- **Answers:** green ✓ correct, amber ≈ almost, red ✗ wrong. The symbols are always shown too.
- Warm low-glare background, and dark mode in ⚙️ Settings.
- 🔊 Listen buttons appear only if your device has a Lithuanian voice installed.

---

## Credits
- Meanings & inflections: English Wiktionary (CC BY-SA 4.0), via the kaikki.org data extract.
- Frequency ranks: OpenSubtitles 2018 Lithuanian word list, hermitdave/FrequencyWords (CC BY-SA 4.0). Each dictionary word's rank adds together the counts of all its forms.
- Core "top 25" lists: hand-picked. Question words (20) and onomatopoeia (15) have fewer because Lithuanian has few common ones.
