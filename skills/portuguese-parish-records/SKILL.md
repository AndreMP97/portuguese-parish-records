---
name: portuguese-parish-records
description: Read, transcribe and search images of old handwritten Portuguese parish registers (registos paroquiais) - baptisms, marriages and deaths from Portugal, the Azores and Madeira. Use for genealogy and family history work when someone shares a page image, wants an entry transcribed, is looking for an ancestor in a parish book, or wants a reading or a cited record checked.
license: MIT
---

# Reading old parish book pages

## Goal
Turn images of handwritten Portuguese church records into reliable text, and find the records that matter to the family being researched. An honest "can't read this" is worth more than a good guess.

## Ground rules
- Read the handwriting from the image itself. Ordinary OCR software fails on this writing, so its output is a hint at most.
- Handwriting-recognition tools (HTR) get names and dates wrong too. Use them to find where to look. A page counts as read only when the image itself was read. Machine readings never prove a link, and never replace a second reading. Don't upload a page to an outside service without the user's approval.
- Never fill a gap with the name you hope to find. Read before you compare: write down what the entry says first, and only then open the list of wanted names. Never write "matches the book" or "parents agree" for lines too faded to read. A name given in the request is not a reading: if the page doesn't clearly say it, mark it [?].
- Never say a page was read if it was only skimmed or couldn't be opened. Wait until the image is fully loaded and sharp. If it stays blurred, it is NOT READ, never a negative.
- The person sending the pages may not be able to read the writing. Don't ask them to decipher it.
- Leave out nothing that contradicts the expected answer.

## Before reading
1. Note the book code, parish, record type and years. Many archives build the code from the place, parish, type, years and image number, as in the made-up `ISLAND-TOWN-PARISH-B-1800-1820_0045`. In Azores codes of this kind, B is baptisms and C is marriages. Open the first pages and check that the book is what you were told: type, parish and years. A book of deaths can be handed over as a book of weddings. If it isn't the right one, stop and say so.
2. List the names wanted, with spouses, parents and rough dates. Keep this list closed while you write down an entry.
3. List the other surnames in the family, to catch unexpected records.
4. Note the image number and the leaf number on the paper. They are often different. The same book can also have different image numbers on two sites: in some Azores books, the numbers on culturacores were 1 or 2 lower than on FamilySearch. Always say whose number it is, and check the dates on the page before trusting it.

## How to read a page
1. **Look at the whole page.** Is it one page or two facing pages? Count the records and note any damage, stains or cut edges.
2. **Rotate and enlarge.** Read in overlapping strips at full size, one record at a time. Raise the contrast if the ink is faint. Always work from the original image, not a small preview.
   - **Faded pages:** never call an entry faded, unreadable or illegible from the whole-page view. First crop that one entry from the largest image available, enlarge it to at least 3 times its size, turn it to grey, darken it and only then raise the contrast. Then try again with different settings. Read the text as well as the margin.
   - **Pale ink:** darken the image before you raise the contrast, because contrast alone wipes pale ink out. In a browser, the CSS filter `grayscale(1) brightness(0.6) contrast(3)` on the full-size image is a good start. This brings back pale ink, but not ink that is gone or covered by ink from the other side. If the names still can't be read, log the entry as NOT READ.
   - **Pale or uneven page, whole page at once:** use local contrast. On a canvas in the browser, compare each pixel with the average of its surroundings (radius 25 to 40 pixels) and strengthen the difference. This made a very faded book readable at whole-page size in testing. Use it to find entries, then read the deciding one enlarged on the original too. The ready script is in "Local contrast script" at the end: use it on every pale page before calling anything faded.
   - **Blank pages:** before listing a page as faded, check if the priest left it empty. He may have written "Branco" or crossed it out, and the faint writing may be ink from the other side, which reads backwards. Log it as BLANK, not as faded.
   - **Ink showing through from the back:** darkening doesn't help here, because it darkens both inks. For one entry that matters, remove the back's ink by computer:
     1. Get the full-size image of the other side of the same leaf. In a book scanned open, the back of the right-hand page of one image is the left-hand page of the next image, and the back of a left-hand page is the right-hand page of the image before. Check it with the leaf numbers.
     2. Turn both to grey and even out the background. Flip the back's image left to right.
     3. Line the two up on strokes that appear in both. Shift, rotate and scale, and work in small areas, because paper bends.
     4. Subtract part of the flipped back from the front. Start at about a third of its strength and change it until the ghost writing fades but the real strokes stay.
     5. Read the result beside the original. A stroke seen only in the cleaned image isn't proof, and subtracting can erase real strokes where the two inks cross.
     In testing, this brought back dates, set phrases and some words, but not safe names. Use it on a deciding entry, not on a whole book. Say in the report that the image was cleaned, and have a fresh reader look at it too.
   - Enlarging doesn't add detail: if the image itself is small, get a larger one before giving up.
3. **Start with the margin.** It often has the names and the record number. Margins can be wrong or missing, so read the record too. Some priests underlined the names of the bride and groom inside the text: look for those first.
4. **Learn the hand.** Use the set phrases that repeat in every record to see how this priest writes each letter. Then use that to read the names. Before reading any surname, find clear examples by the same priest of common short ones, such as Roiz, Frz, Miz, Glz and Alvz, and compare every later surname with them. When the hand changes, start again. For a difficult priest, find the set words in five entries and compare the shape of each letter before reading any name. In testing, entries that several readers had given up on were read this way, with the local contrast script at R = 32, GAIN = 2.5.
5. **Transcribe the record**, line by line for important ones.
   - Mark where the entry starts and ends. A name from the entry above, or from the facing page, can slip into ours. Before saying that a cited page shows a different couple, read every entry on both facing pages. Inside one entry, check that the mother you write comes right after the father's name and isn't the bride, or a name from the line above or below.
   - Mark where the witnesses begin ("testemunhas", "sendo presentes"). A witness is easily taken for the groom, the bride or a parent: a wedding witness can end up recorded as the bride's father. Accept a parent only when "filho de" or "filha de" comes before the name.
   - Mark where the set opening formula ends and the names begin. Words such as "Concilio Tridentino" are not names.
   - Quote the birthplace clause word for word. Read it to the last letter: "natural" is one person, "naturais" (or "naturaes") is two or more, often the parents. Say who "este", "esta", "aquelle" and "aquella" point to before giving anyone a parish. Do the same with "elle" and "ella" before giving each parent a birthplace.
   - For a wedding, give both sets of parents, or say NOT NAMED (you read it and they aren't there) or NOT EXTRACTED (you didn't copy it).
   - Keep three things apart: the text as written, the modern form of names and dates, and what you conclude.
   - After "digo" (I mean), use the corrected words. Note the first wording only as the correction it was.
   - Copy names exactly. Never drop a "de".
   - A name split across lines can be misread as another name: join the end of one line to the start of the next before accepting a parent's name. First separate the margin from the text: a margin word that touches the split can invent a second surname. Places split too: "natural de por-tugal" can be misread as "natural desta villa", which hides where the person came from. Join the lines and read every letter after "natural de" before giving a place.
6. **Read to the last line.** Corrections, grandparents and signatures are often at the end.
7. **Read the side notes.** They may give a later marriage or a death date. Copy them literally before interpreting them, and say what each one records. "Certidão" means that a copy was issued on that date, not that someone married or died. An inspection note above an entry has its own date: don't take it as the date of the entry. The name in the margin must agree with the name in the text; if not, read both again.
8. **Read the key names and dates a second time**, from the image and not from your first text. When parents or identity rest on a decisive, faint or disputed reading, do this without looking at the first reading, and report if the two differ. Before anything is called PROVEN, the second reading comes from a fresh session that sees only the image: don't give it the wanted names, the first reading or the question. Record both readings. Two readings that agree can still both be wrong: compare the letters of each parent's surname with the priest's clear examples too. If they disagree on a parent, that parent is UNRESOLVED. If the second reading shows another couple or another record, withdraw the finding and say so. A note that only says "blind-checked" is not a second reading.
9. **Check whether the record continues** on the next page or began on the one before. Ask for that image only if it matters.

## What each record normally says

**Baptism:** date of baptism, child's name, birth date, parents, where they are from and live, grandparents (more common in later records), godparents, priest.
- Typical words: "baptizei", "puz os santos óleos", "nasceu aos", "filho legítimo de", "neto paterno de", "neto materno de", "foi padrinho".
- Godparents are not grandparents. Before naming a couple as grandparents, find the word that says so: "neto" or "avós", not "padrinhos". When a godparent acts by proxy ("por procuração"), name the godparent, the proxy and any title separately, and check the title against its own letters.

**Marriage:** date, groom and his parents, bride and her parents, where each was baptised, any earlier spouse, dispensations, witnesses, signatures.
- Typical words: "se receberam", "em minha presença", "natural e baptizado", "freguês de", "viúvo que ficou de", "dispensados no grau de consanguinidade", "testemunhas".
- A consanguinity dispensation means that the couple were related. Always report it.

**Death:** date, name, age, spouse or parents, sacraments, will, burial place.
- Typical words: "faleceu da vida presente", "de idade de", "casado com", "viúva de", "fez testamento", "foi sepultado".

**Other useful words:** "defunto" or "já defunto" (already dead), "exposto" or "enjeitado" (foundling), "pais incógnitos" (parents unknown), "terceiro do nome" (third child of that name), "morador" (living in), "fregues" (parishioner), "dezobrigado" (did the Easter duty in that parish; it doesn't say "morador"), "solteiro" or "solteira" (single; after a name it is a state, not a surname), "era ut supra" (date as above), "sub conditione" (baptised in case an earlier baptism wasn't valid; it doesn't mean foundling).

**Latin records:** names change their ending. "Filius Joannis" is "son of João", not a different name.

## Common abbreviations
The end letters are often raised above the line.

- **First names:** M.el Manuel, M.a Maria, Ant.o António, Fr.co Francisco, Fr.ca Francisca, J.o João, Joze or J.e José, D.os Domingos, Cn.a Catarina, Izabel Isabel
- **Surnames:** Roiz Rodrigues, Frz Fernandes, Glz Gonçalves, Alz or Alvz Álvares or Alves, Miz Martins, Per.a Pereira, Frr.a Ferreira, Medr.os Medeiros, S.a Silva, Olivr.a Oliveira
- **Words:** f.o filho, f.a filha, m.er mulher, leg.o legítimo, freg.a freguesia, n.al natural, d.o dito, q or q.e que, p.a para, V.a vila or viúva, V.o or V.uo viúvo (widower), Igr.a igreja, test.as testemunhas
- **Titles:** P.e padre, Cap.am capitão, Alf.es alferes, Vig.ro vigário, D. dona or dom
- **Months:** 7bro September, 8bro October, 9bro November, Xbro or 10bro December. They are not July to October.

The same short form can mean different things: "fr~" can be Fernandes or Ferreira. Decide from the sentence, the family and the parish in the entry. Always quote the short form beside the expanded name, and say when you can't decide. "Frz" is usually Fernandes, not Ferreira: check it against the priest's other entries before adding a child to a family. A raised "a" or "o" can decide a child's sex: compare it with the same priest's "Ant.ª" and "Ant.o" on the page.

## Easy mistakes
- **Long s** looks like f. Double s may look like fs.
- **u and v, i and j**, are often the same letter. So are **c and ç** where the cedilla is missing.
- **m, n, u and in** can all look like a row of strokes. Count the strokes.
- **Capitals** L, S, J, T and F are easy to confuse.
- **Numbers in words:** seis and sete, sessenta and setenta, três and treze, seiscentos and setecentos. Check them against the records before and after, which are normally in date order.
- **Similar names:** Luzia and Luiza, Mariana and Maria Ana, Jacinto and Jacinta, Francisco and Francisca, Bernardo and Bernardino, Bárbara and Bernarda. Two sisters can have names this close, so read the letters before saying that a bride married twice.
- **Birth and baptism dates** are different. Keep both.
- **Days and months:** copy them in words and check them twice. Easy to confuse: vinte e seis, vinte e sete and vinte e oito; onze, sete and doze; dez and dous; Março and Mayo; Outubro and Novembro. For a doubtful month, such as Junho or Julho, compare it letter by letter with the same word elsewhere on the page before using a gap between dates as a check.
- **Ages:** quote the unit. Months read as years changes the person. Read an age or a day written in words letter by letter: "vinte e dois" is not 32, and "desoito" is not 13 or 20.
- **Short surnames and names of parents:** these are easy to misread: "Roiz" (Rodrigues) as another short surname, a surname as a different one with the same capital, "D.os" (Domingos) as João, "pedreiro" (mason) as "já defunto". Enlarge each parent's name to at least 3 times its size and read it twice, letter by letter.
- **Years:** check each date against the first and last year of the book. A date after the book ends is misread, often by ten years.
- **Year counted from Christmas:** some priests started the new year on 25 December. For example, an entry of 27 December written as 1701, between November 1700 and January 1701, is 27 December 1700. Give both: the year as written and the year we would use.
- **Later copies:** some old books survive only as a copy made centuries later. Look for a note on the first pages, or a modern hand. The copyist can have misread the original, so say that it is a copy, and don't correct its names without a second record.
- **New or unusual surnames:** treat one reading as doubtful until you compare the letters with words you know on the same page, by the same priest. Measure it too, against a known surname close by: if the written word is too long or too short for the reading, the reading is wrong.
- **A blotted or abbreviated parent's name:** look for another entry by the same priest that names the same couple, such as the wedding of a brother or sister, and compare the letters. A sibling's wedding can settle a parent's first name that was misread in the first one.
- **"Já defunto"** after a name is not a surname or a place.
- **Patron saints:** the priest can write the wrong one. Identify the parish by the locality and the book, and quote the saint as written. Two names for the same feast, such as Candeias and Purificação, may be the same parish: ALMOST CERTAIN until a record joins them. A parish can also change its patron. Read the neighbouring entries before calling a saint a misreading.
- **Old spelling:** Joze, Thereza, Ignacio, Joaquina and Roza. Give the original spelling in the transcription and the modern form in the summary.
- **Ink from the other side** of the paper can look like accents or letters.

## Marking doubt
- `[?]` after a word: likely, but not certain
- `[Pereira / Ferreira]`: two possible readings
- `[illegible]`: can't be read
- `[...]`: you left words out of a quote
- `[torn]`, `[stain]`, `[cut]`: the paper is damaged. If one letter is left, give that letter and don't complete the name.
- `f(ilh)o`: letters added to complete an abbreviation
- `[margin: ...]`: written in the margin
- `[later note: ...]`: added afterwards, often in another hand. Give its own date if it has one.

Never remove these marks later without looking at the image again. If the doubt is in a name, date or place that decides the match, say so in the summary too.

## Searching many pages
This section is for an approved search through a book. When the job is to check a cited record, open only the image cited. If the record isn't there, stop and give the book, years, names and spellings to search for.

0. Start with a reading test on a page of the same book with known entries, without looking at the answer. If a name or date is wrong, read more slowly and enlarge more before going on. Earlier "not found" results by the same reader then have to be read again. Put the test at the top of the report.
1. Work in batches of 5 to 10 images, in order. If the site allows it, save the batch of images, close the site and read from the copies. On Digitarq, the viewer of several Portuguese archives, this is faster with its own addresses: `https://digitarq.arquivos.pt/api/rdigital/BOOK_ID?fromIndex=0&max=400` lists the images in order, and `https://digitarq.arquivos.pt/rdigital/dissemination?fileId=ID` opens one. BOOK_ID is the long code in the viewer link.
2. For each image, log the image number, leaf, dates covered, and the names in every record. To find a wedding faster, read the margin of every entry first, and the full text only when the margin has a wanted name or can't be read. Cover the whole range you were given before reporting, and name every unread image: never end the list with "etc." or "see notes".
3. Mark each one READ, PARTLY READ or NOT READ, with the reason. Never drop a faded page: it stays PARTLY READ or NOT READ until its entries have been enlarged one by one. For each page left like that, give the exact link, the image number and whose numbering it is, where the entry is on the page, what you tried, and which wanted record could be there.
4. Check every record against the wanted names and the other surnames in the family, including parents, spouses, godparents and witnesses. Look for every wanted couple of the branch in the same pass, and log which ones you looked for. Before finishing, compare every line of your own list with the wanted names again, allowing for a misread first name: the wanted record is often already in the list with one name misread, such as Ana for Inês or Francisco for Pedro.
   After each batch, read one entry in ten again from the image, without looking at your list. If a parent's surname comes out different, read the whole batch again: a list with misread surnames makes every "not found" worthless.
5. Compare the dates between images, to notice a missing page or a jump in years. Leaves can be bound out of order: take the year from inside each entry, never from the page before. For each unread gap, give the dates from the pages on both sides, and list only what could fall inside them.
6. Some books have archive index sheets between the pages. Use them to jump to a date, then read the record itself.
7. Read likely matches again at full size.
8. If the parents or place match but the child's name doesn't, read the name again before passing over the entry.
9. Before calling a baptism missing, check the last pages of the book and any added leaves. A missed baptism could be written in years later.
10. Say "not found" only for pages marked READ. List all the others. While faded pages in the right years are still unread, the result is "not found yet", never a closed search.

## Is it the right person?
A matching name is not enough. Compare the spouse, parents, parish, dates and occupation.

- **Yes:** the spouse or parents match and nothing contradicts it.
- **Possible:** the name fits, but there isn't enough to prove it.
- **No:** a parent, spouse, place or date contradicts it. Say which one.

Widower or son: "V.o de" or "V.uo de" after a groom's name is "viúvo de", so the woman named next is his late wife, not his mother. A burial place after her name ("sepultada nesta Igreja") points the same way. Compare the capital V with the same priest's "Vicente" or "Vig.ro", and the f with his "f.a", before reading "f.o". A widower's entry often leaves out his parents: write NOT NAMED, and look for them in his first wedding.

Widow or daughter: when a bride's entry names one man and no mother, check whether he is her late husband before calling him her father. Quote the exact word, such as "viúva de" or "filha de". "Viúva de" followed by a place can say where she lived, not who her husband was: check how that priest writes other widows on the page.

Tell apart what the page says and what you conclude from it. If this record disagrees with another, show both.

## How to report
Start with the answer: is it the record that was wanted or not?

Then, for each relevant record:
1. **Where:** exact link, book code, image number and which site's numbering it is, leaf, side, and position on the page, such as "right-hand page, second record".
2. **What it is:** type, date and parish.
3. **People:** names, parents, grandparents, spouses, godparents and witnesses, with their places.
4. **What is new:** facts not known before.
5. **Side notes and corrections.**
6. **Doubts:** words that are uncertain, and why they matter.
7. **Transcription:** the full entry in the original Portuguese, for records that match or decide a match. A summary in short forms is not enough.
8. **Match:** yes, possible or no, with the reason.

For a batch, add which images were read, partly read and not read. Put every unread entry and its link in the report itself, never only in search notes or a ledger. End with the one record that would help most next.

Keep the summary short, in plain words and in the user's language. Keep transcriptions in the original Portuguese or Latin. Refer to living people, or people who may be living, by first name only.

## Local contrast script
Run this in the page that shows the book image, once the image is fully loaded. It works on the largest image on the page and lays the cleaned copy on top. It changes nothing on the site.

```js
(() => {
  const R = 30, GAIN = 4; // second setting: R = 40, GAIN = 6
  const img = [...document.images].sort((a, b) => b.naturalWidth - a.naturalWidth)[0];
  const w = img.naturalWidth, h = img.naturalHeight, W = w + 1;
  const c = document.createElement('canvas'); c.id = 'lc'; c.width = w; c.height = h;
  const ctx = c.getContext('2d'); ctx.drawImage(img, 0, 0);
  const d = ctx.getImageData(0, 0, w, h), p = d.data;
  const g = new Float32Array(w * h), S = new Float64Array(W * (h + 1));
  for (let y = 0; y < h; y++) for (let x = 0, row = 0; x < w; x++) {
    const i = y * w + x;
    g[i] = 0.3 * p[4 * i] + 0.59 * p[4 * i + 1] + 0.11 * p[4 * i + 2];
    row += g[i]; S[(y + 1) * W + x + 1] = S[y * W + x + 1] + row;
  }
  for (let y = 0; y < h; y++) for (let x = 0; x < w; x++) {
    const a = Math.max(0, x - R), b = Math.min(w, x + R + 1);
    const t = Math.max(0, y - R), u = Math.min(h, y + R + 1);
    const mean = (S[u * W + b] - S[t * W + b] - S[u * W + a] + S[t * W + a]) / ((b - a) * (u - t));
    const i = y * w + x; p[4 * i] = p[4 * i + 1] = p[4 * i + 2] = 215 + (g[i] - mean) * GAIN;
  }
  ctx.putImageData(d, 0, 0);
  document.getElementById('lc')?.remove();
  c.style.cssText = 'position:fixed;left:0;top:0;z-index:99999;max-width:none';
  document.body.append(c);
  return w + ' x ' + h;
})()
```

- **Check the size it returns.** If it is small, the page is showing a preview: open the full-size image first.
- **Move and enlarge:** `Object.assign(document.getElementById('lc').style, {width: '6000px', left: '-3000px', top: '-800px'})`. Use at least 3 times the normal size for a name, then take the screenshot.
- **Take it off:** `document.getElementById('lc').remove()`.
- **Two settings:** try the second one (R = 40, GAIN = 6) before marking an entry NOT READ.
- **If it gives a security error**, the site keeps its images on another address. Open the image itself in its own tab and run it there, or use the CSS filter from "How to read a page". Don't try to get around a login or a human check.
- It makes pale ink clearer, and stains and ink from the other side too. It doesn't bring back ink that is gone. Say in the report that the image was cleaned, and check the deciding names on the original.