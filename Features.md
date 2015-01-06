Features
========

Components
----------

### DataTable

This extension of Wicket's `DataTable` provides ways to better interact with a Table, specifically rows, and several developer convenience features.

* [[markup.repeater.data.table]]
* [[markup.repeater.data.table.flex]]

### Bootstrap integration

Several of flex-ui components and behaviors model and integrate [bootstrap](http://getbootstrap.com) components and their JavaScript features.

* [[markup.css.Buttons]] Enums and constants for bootstrap buttons and required CSS classes
* [[markup.css.icon.GlyphIconType]] Bootstrap Glyphicon integration

* [[markup.html.alert]] Wicket `Border` that integrates [alert messages](http://getbootstrap.com/javascript/#alerts)
* [[markup.html.basic.Icon]] Container to display an icon sprite based on an `IconType`
* [[markup.html.button]] Button lists, dropdown buttons
* [[markup.html.dialog.Dialog]] Modal dialogs
* [[markup.html.nav]] Dynamic navigation bars
* [[markup.html.panel.AlertPanel]] Alert panels

* [[ajax.markup.html.dialog.form.AjaxFormDialog]] AJAX responsive form within a modal dialog
* [[ajax.markup.html.dialog.form.AjaxButtonRadioChoice]] A button group that allows single-choice selection in Forms
* [[ajax.markup.html.dialog.form.AjaxEnumRadioChoice]] `AjaxButtonRadioChoice` that is bound to an enum
* [[ajax.markup.html.link.IndicatingButton]] Button that shows an indication text while it performs an AJAX action


Behaviors
---------

Models
------

Utilities
---------

The `org.cdlflex.ui.util` package contains a variety of helpful utilities for developing with Wicket.

* [[utils.compare]] Different `Comparator` implementations used with Wicket Models
* [[utils.convert]] Different re-usable `IConverter` implementations
* [[utils.convert.date]] Converters for different date formats (e.g. java `SimpleDateFormat` to [momentjs](http://momentjs.com) formats)
