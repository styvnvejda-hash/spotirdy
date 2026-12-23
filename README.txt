WHICH SONG WINS – nasazení na GitHub Pages

1. Nahrajte index.html do kořene GitHub repository (Add file > Upload files).
2. Commit changes.
3. V Settings > Pages ověřte Deploy from a branch, main, /(root).
4. Adresa stránky bude https://UZIVATEL.github.io/which-song-wins/ (pokud se repository jmenuje which-song-wins).
5. V Spotify Developer Dashboard přidejte tuto přesnou HTTPS adresu jako Redirect URI.
6. Vraťte se na web a klikněte na Připojit Spotify.

Aplikace používá OAuth Authorization Code s PKCE a nevyžaduje Client Secret.
Spotify API poskytuje až 50 top tracks v každém ze tří časových období; aplikace je sloučí a odstraní duplicity.
Spotify nemusí poskytovat audio preview URL; aplikace proto zobrazuje obaly a vítězný TOP 10 odkazuje na Spotify.
