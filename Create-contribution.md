In order to create a contribution (as well as to edit/delete it),
you have to be logged in, and you have to have sufficient permissions for that particular contribution. If you go to 'My contributions' and click on 'New contribution', a new record opens with all the [core metadata](https://github.com/Dans-labs/dariah-contrib/wiki/Core-metadata-fields), as shown in the screenshot below.

[wiki_startcontribution_03]

Once the record has been created, it appears in the list under 'My contributions'. To open it again, click on the arrow next to the title. Each field can be edited now, by clicking on the pencil icon. The editable field is closed again after clicking on the return icon. All changes are now saved automatically. If you wish to delete the entire record, use the trash button in the upper right corner of the record.

[wiki_editcontribution_04]

Note that links in descriptive fields are clickable. Note also that values from a limited value set are also clickable and lead to the list of all possible values.

Below the field you see a list of assessments for this contribution.

In general, when this application shows you an item for which so-called *details* exist,
you will see those details below the fields of the icon,
together with controls to ad/remove details.

# Towards the edit form
Let's open an edit form by clicking the pencil button.

![i](Shots/Contrib-Edit3.png)

## Several kinds of fields
Have a look at the various types of fields in which you can enter information:

* **multiple/single choice fields**:
  you select one or more values from a given list of values.
  If the list is long, you can start typing to narrow down the choices, before you click on a choice.
  Some lists accept new values (e.g. the keywords list). Just type a new value and click as indicated
  in the picture.
  ![i](Shots/Contrib-Edit4.png)
* **markdown fields**:
  most extended stretches of text use markdown fields. You can enter formatted text, with bold, italic,
  bulleted lists, numbered lists, section headings, images and hyperlinks, by means of a very simple
  syntax. Markdown is the new language on the web to write down your narrative,
  without being distracted by the quirks of HTML or word-processors such as Word.
  Here is a [list of what you can do](https://guides.github.com/features/mastering-markdown/#syntax). 
  When you are editing a Markdown field, there will appear a cheatsheet just below your field:
  ![i](Shots/Contrib-Edit6.png)
  And when you click the markdown icon, you see how your formatted text will appear to the readers.
  ![i](Shots/Contrib-Edit7.png)

* **other fields**:
  Note that fields either accept a single value, or a list of values. If a field accepts a list,
  there are controls to add/remove members of the list.
  If a field expects a number, it will notify you if your input is not a number.
  Some fields may use custom checks to help you enter proper values.

# Saving your changes
As soon as you have changed a value somewhere, the background of that value
will change color, to indicate that the value is *dirty*, i.e. different from the value
stored in the database.

![i](Shots/Contrib-Edit5.png)

You will also get an orange save button at the top left of your form.
If you click it, all changes to your form will be saved.

You can also undo your changes before saving: the form will be restored to the last-saved values.
