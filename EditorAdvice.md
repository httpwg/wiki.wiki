_This page captures general advice to document editors about working with IETF tools and processes._

**See also the [Style Guide](Style-Guide)**.

## Getting Started

Once you've been appointed as an editor by the Chairs, your first task will be to get a `-00` draft published. 

1. Send your GitHub username to the Chairs if you're not already a member of the `Editors` team, and they'll add you.
2. Create a PR with your new draft added to the root directory of the repo, with a name in the format `draft-ietf-httbis-NAME.md` (assuming you're using Markdown; see "Editing Formats" below).
3. Ask for review by the Chairs to make sure everything is in order.
4. Once it's merged by the Chairs, follow the instructions in `SUBMITTING.md` to publish your `-00`.

Usually, a `-00` draft has few, if any, differences from the draft that was adopted, to serve as a stable basis for future diffs. By convention, however, we add a section to the top of our drafts with links for the convenience of readers; e.g.,

~~~ markdown
--- note_Note_to_Readers

*RFC EDITOR: please remove this section before publication*

Discussion of this draft takes place on the HTTP working group mailing list
(ietf-http-wg@w3.org), which is archived at <https://lists.w3.org/Archives/Public/ietf-http-wg/>.

Working Group information can be found at <https://httpwg.org/>; source
code and issues list for this draft can be found at
<https://github.com/httpwg/http-extensions/labels/cache-header>.
~~~

## Editing Formats

The canonical format for RFCs is now XML. However, we recommend authoring in Markdown -- specifically, [kramdown-rfc2629](https://github.com/cabo/kramdown-rfc2629). That format is not only easier to edit, it's also easier for the community to review (think of the diffs) and provide input to in the form of PRs.

See [this cheatsheet](https://github.com/cabo/kramdown-rfc2629/wiki/Syntax) for details of that syntax.

You can of course use any text editor; however, we encourage using one that supports [EditorConfig](https://editorconfig.org).

## Repo Etiquette

You can use PRs to manage your edits, or you can commit directly to the `main` branch. Please refrain from making edits to drafts other than your own, even if you feel they are helpful. Of course, you can propose changes with PRs, just as any other participant can.

Likewise, please refrain from making edits to the repository administrative files (e.g., `README.md`), adding labels, etc. without consulting the Chairs.

## CI

We use [Martin Thomson's I-D template](https://github.com/martinthomson/i-d-template) for most of our specification repos. It uses CI to automatically build text and HTML versions of the draft(s) on the `gh-pages` branch so that they can be referenced. 

Note that on the `http-extensions` repo, `make lint` will run [rfc-http-validate](https://github.com/mnot/rfc-http-validate). That will assure that all `artwork` and `sourcecode` blocks with a type of `http-message` are proper HTTP messages -- either complete or partial (e.g., just headers).

In the markdown syntax, you can flag sections for validation like this:

    ~~~ http-message
    Foo-Header: bar
    Bar-Header: baz
    ~~~

If you use [Structured Fields](https://httpwg.org/specs/rfc8941.html), add the fields your specification defines to `sf.json` to validate their basic syntax.

## Working Group Last Call

Once you and the chair(s) agree that the document is ready, the chair(s) will announce Working Group Last Call (WGLC).

WGLC generally lasts two to four weeks, depending on the length and complexity of the document. The goal is to make sure that there are no lingering design or editorial issues in the document, and that the Working Group agrees that it's ready for publication.

As such, it's important to track the status of issues raised in WGLC, to make sure that nothing is overlooked. Large changes in WGLC are discouraged unless there's good consensus to make them; last-minute changes often introduce errors. On the other hand, fixing a problem before the document ships is preferable to fixing it in an updated RFC.

Once the WGLC period is over, the chair(s) will assess whether consensus was achieved. If only small changes are necessary to the document, this is easy to establish; if major surgery was necessary, an additional (often briefer) WGLC might be required. 

As part of the WGLC process, the chair(s) will nominate a Document Shepherd; it is often a chair, but it could be someone else. The Shepherd is responsible for creating a [writeup for the IESG](http://ietf.org/iesg/template/doc-writeup.html) that describes the document's history and consensus around it, so that the IESG has a better idea of what they're looking at.

## IETF Last Call

After the Working Group has approved a document, the Document Shepherd will forward their writeup to the responsible Area Director. The AD may make some comments on the document in a preliminary review; once they're addressed, an announcement will go out for IETF Last Call, announced on the [ietf-announce list](https://mailarchive.ietf.org/arch/browse/ietf-announce/).

IETF LC usually lasts two weeks, and while some discussion will CC the Working Group mailing list, some may not; as a result, it's best to temporarily sign up to the [list-call mailing list](https://www.ietf.org/mailman/listinfo/last-call) if you aren't already.

Many of the comments will be regarding editorial clarifications; you can incorporate them as you see fit. If there are substantial objections or problems with the content of the document, this will need to be taken back to the Working Group for discussion, and you should rely on your chair(s) to manage that discussion.

Keep in mind that IETF Last Call isn't making any decisions about your document; it's merely serving as input to the next step, IESG evaluation.

## IESG Evaluation

Once IETF Last Call has finished, your document will enter IESG evaluation. You will receive e-mails from many Area Directors with two kinds of feedback:

* **DISCUSS** means that they want a discussion of a particular point. This effectively puts your document on hold until the DISCUSS is resolved; as a result, there are [established criteria](https://ietf.org/about/groups/iesg/statements/iesg-discuss-criteria/) for what's in scope, and if you feel that they've been exceeded, you should talk to the WG chair(s). Otherwise, you should respond to the point raised.

* **COMMENT** is just that; something that the AD noticed that they're commenting on. It's polite to respond to COMMENTs with an explanation of what something is like it is, or a short note saying that the suggestion has been incorporated. However, COMMENTs do not hold up progress on the document, so the _can_ be ignored.

In both cases, an Area Director's word is not law; if you believe that they are incorrect, don't have all of the context, or are going against consensus established in the WG, you should say so.

IESG evaluation may take some time; most ADs will read the document, and have a number of other documents they'll be processing in parallel. Keep an eye on your document's data tracker status page to see when it's on the agenda for a call; generally, you'll get most of your feedback right before it.

## AUTH48

Once your document is approved by the IESG, it will go to the [RFC Editor](https://rfc-editor.org/) for editing; once completed, they will contact you with an AUTH48 notice.

That e-mail will likely contain a number of questions about the document; go through it carefully and respond to each one. They will incorporate the changes and send you a new set of links to XML files and diffs.

Because errors can be and have been introduced by the RFC Editor, we **strongly recommend** following this process during AUTH48:

1. Download the latest XML file for the RFC-to-be (the RFC Editor will provide a link).

2. Locally diff that XML file to one generated from the repo (e.g., `make draft-ietf-httpbis-mydraft.xml`). Do **not** use the RFC Editor's supplied diff, and do **not** diff the text file; we recommend using a tool that's able to ignore changes in whitespace (like Apple's FileMerge). Using `rfcdiff` is not recommended, as it hides many differences.

3. For each difference you see:

   a. Ignore changes to non-semantic whitespace, default XML attributes and similar things. Over time, we aim to remove these differences from the XML generated by our toolchain.

   b. If the change is acceptable, commit the corresponding edit to the repo document.

   c. If you have issues with the change, bring it up clearly with the RFC Editor.

4. Return to step 1 until you and the RFC Editor are both satisfied that the document has no issues.

5. Generate text and HTML versions (e.g., `make draft-ietf-httpbis-mydraft.[txt,xml]`) of the specification and verify that there are no rendering issues.

6. Once you are certain there are no issues remaining, respond to the RFC Editor's e-mail and explicitly approve publication (e.g., "I approve publication").

Note that the XML you approve is not the XML that will be published; that will be generated by running the approved XML through `xml2rfc --preptool`. We are currently evaluating whether this step needs further oversight.