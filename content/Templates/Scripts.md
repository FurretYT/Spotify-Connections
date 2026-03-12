<%*
const unresolvedLinks = app.metadataCache.unresolvedLinks;
let count = 0;

for (const [sourceFile, links] of Object.entries(unresolvedLinks)) {
    for (const [newNoteName, linkCount] of Object.entries(links)) {
        // This creates the file if it doesn't exist
        await app.vault.create(newNoteName + ".md", "");
        count++;
    }
}
new Notice(`Created ${count} new notes!`);
%>