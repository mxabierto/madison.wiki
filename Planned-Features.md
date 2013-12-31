This page describes planned Madison features.  These will be further broken down into issues / releases.

## Milestones

* 1.4 - Add ability to add notes to documents
  * __Status__ : Annotations API created, currently integrating Annotator, still needs authentication
  * Annotations will be done via [Annotator](annotateit.org)
* 1.5 - Create documents in Markdown
  * __Status__ : Initial iteration finished.  Merged into master.
* 1.6 - Ability to import US House spec'd XML bills
  * This will mainly consist of converting the XML documents into Markdown
* 1.7 - Granular user levels and document ownership
  * Document owners need to be able to edit their own documents
    * Each edit should be done as a git commit to easily version the document
  * More user levels need to be added - Administrator, Editor, Owner, Staff, General, etc.
* 1.8 - Incorporate user annotations into the body of the documents
* 1.9 - Display document history and milestone diffs
* 2.0 - Add testing suite and polish documentation

## Planned Features

* Create reputation system
  * Users will accrue points for various activities on Madison such as annotations, conversations, document incorporations
* Add extra information on bills
  * Sources will include Google news, third-party reviewers, etc.
* Add printable document versions including diffs