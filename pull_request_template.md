[VAREWEB-XXXX](https://farmalogg.atlassian.net/browse/VAREWEB-XXXX)

Depends on: Farmalogg-AS/<repo>#<number>
Used by: Farmalogg-AS/<repo>#<number>
Same change as: Farmalogg-AS/<repo>#<number>

<!-- What changes for users or consumers, in a sentence or two. -->

**Choices:** <!-- How you read the ticket where it's open, why you chose an approach, and what you left out. -->

**Contracts:** <!-- New or changed endpoints, fields, file formats and translation keys. -->

**Testing:** <!-- How you tested what the tests don't cover. -->

**Door:** <!-- two-way if reverting the merge undoes it, one-way if not, e.g. it deletes data -->

**Blast Radius:** <!-- What could break, e.g. the Apotek export. -->

**Deploy:** <!-- Manual steps such as `terraform apply`, with the exact commands. Name a merge order only if merging in another order breaks the build or causes conflicts, e.g. a dependency that isn't released yet. Deploy order between services doesn't matter. -->

<!--
- Write in the domain language from GLOSSARY.md (Farmalogg-AS/root), and keep it brief: only what a reviewer needs
  that neither the ticket nor the commits say.
- Depends on and Used by link the PRs in other repos for the same ticket. Open the PR the others depend on first.
- Same change as links the PR in another repo that makes the same change without depending on this one, such as a
  dependency bump.
- Leave out Depends on, Used by, Same change as and any label that has nothing to say. A label can have bullets under
  it.
- That it builds and the tests pass is a given, so leave it out.
-->
