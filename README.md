# language-packs

Data-only language packs for the ddkits kids games (Apex Kids first).

Each release is one game, one language and one pack version, for example
`apexkids-es-1`. It holds a JSON manifest (captions, the alphabet table, byte
ranges) and two blobs of recorded voice lines (Opus and AAC). There is no
code, HTML, CSS or images: only JSON strings and numbers, plus audio.

`index.json` on `main` lists the current pack for each game and language,
with sizes and SHA-256 hashes. The apps download a pack only when a parent asks
for it behind the parental gate, and check its hashes before they use it.
