# Portuguese parish records

An [Agent Skill](https://agentskills.io) that helps an AI assistant read old handwritten Portuguese parish registers (*registos paroquiais*): baptisms, marriages and deaths from Portugal, the Azores and Madeira.

It is for family historians who have a page image and need to know what it says, and how far to trust the reading.

## What it does

- Transcribes entries in the original Portuguese, with every doubtful word marked.
- Explains the set phrases, abbreviations and old spellings, such as *Roiz* for Rodrigues or *8bro* for October.
- Recovers pale or faded pages with image settings and a small browser script.
- Searches many pages and logs which were read, partly read and not read.
- Checks whether a record is really about the right person, not just someone with the same name.
- Avoids common traps: witnesses taken for parents, godparents taken for grandparents, a late wife taken for a mother.

## Install

**Claude app:** download this repository as a ZIP and unzip it. Zip the folder `skills/portuguese-parish-records` on its own, then upload that ZIP where you manage skills in Claude's settings.

**Claude Code:**

```
claude plugin marketplace add AndreMP97/portuguese-parish-records
claude plugin install portuguese-parish-records@portuguese-parish-records
```

**Other agents that support skills:**

```
npx skills add AndreMP97/portuguese-parish-records
```

## Use

Attach the largest page image you can get, and ask, for example:

- "Transcribe the second entry on the right-hand page."
- "Is there a baptism of a Maria, daughter of João and Ana, on these pages?"
- "I was told this wedding names the groom's parents. Check it."

## What it runs and your data

The skill is one text file with instructions. It has no server, collects nothing and sends nothing anywhere. It includes one short JavaScript snippet that the assistant can run in the browser page showing a book image, to make pale ink clearer. The snippet only reads that image and draws a copy on screen. The skill tells the assistant not to upload a page to an outside service without your approval.

See the [Privacy policy](PRIVACY.md).

## Limits

AI misreads old handwriting, sometimes with confidence. The skill asks for doubts to be marked and for key names to be read twice, but it can't remove the risk. Check the image yourself, or ask an experienced reader, before you add anyone to a tree. Follow the rules of the archive that hosts the images.

## Credits

Created by [AndreMP97](https://github.com/AndreMP97), from hands-on work with real parish books, and written with the help of Claude.

## Contributing

Corrections, abbreviations and reading tips are welcome. Please leave out details about living people.

## Em português

Uma *skill* para assistentes de IA que ajuda a ler registos paroquiais portugueses manuscritos: batismos, casamentos e óbitos. Transcreve no português original, assinala as dúvidas e verifica se o registo é mesmo da pessoa procurada. As leituras podem ter erros, por isso confirme sempre na imagem.

## License

[MIT](LICENSE)
