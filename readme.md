# (WIP) gitgs

As of this commit, this code is entirely untested.

Git your Google Sheets.

## AI Disclaimer

This tool is being developed by an AI under my specific direction.  
I have reviewed the source code to the best of my ability to ensure its correctness and quality.  

**Use at your own risk:** I am not responsible for any issues relating to or arising out of your use of this software.

## TODO

Get oauth working with embedded server or via displaying URL.

## What is it?

Use git to handle and access Google Sheets.
Simply "clone" a spreadsheet, make changes, commit the changes into git, and push.

## Usage

Get service credentials from Google scoped to access gsheets.

Do `git-remote-gs login`.

Take a url like:
https://docs.google.com/spreadsheets/d/long_id/edit
and do:
`git clone gs:long_id:/permanant/path/to/credentials.json`
Make changes to 1.tsv, .1.name, .1.formulas, etc.
```
git add .
git commit -m "add some numbers"
git push
```

The tool is designed to fail fast.
If you or someone else makes an edit to your spreadsheet, via the web for instance, you'll need to do a `git fetch` and `git merge` before pushing again.

