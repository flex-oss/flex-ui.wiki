Features
========

Components
----------

### DataTable

This extension of Wicket's `DataTable` provides ways to better interact with a Table, specifically rows, and several developer convenience features.

* [[markup.repeater.data.table]]
* [[markup.repeater.data.table.flex]]

### Form components

* [[markup.html.form.ClassChoiceRenderer]] An `IChoiceRenderer` to render a choice of different `Class` objects
* [[markup.html.form.EnumDropDownChoice]] A `DropDownChoice` that renders an Enum
* [[markup.html.form.NumberField]] `NumberTextField` convenience implementation

### Bootstrap integration

Several of flex-ui components and behaviors model and integrate [bootstrap](http://getbootstrap.com) components and their JavaScript features.

* **CSS**
  * [[markup.css.Buttons]] Enums and constants for bootstrap buttons and required CSS classes
  * [[markup.css.icon.GlyphIconType]] Bootstrap Glyphicon integration

* **Markup**
  * [[markup.html.alert]] Wicket `Border` that integrates [alert messages](http://getbootstrap.com/javascript/#alerts)
  * [[markup.html.basic.Icon]] Container to display an icon sprite based on an `IconType`
  * [[markup.html.button]] Button lists, dropdown buttons
  * [[markup.html.dialog]] Modal dialogs and related components
  * [[markup.html.dialog.form]] Form in modal dialogs
  * [[markup.html.form.ButtonMultipleChoice]] Checkbox group form component rendered as a button group
  * [[markup.html.form.ButtonRadioChoice]] Like `ButtonMultipleChoice` for single-choice radio buttons
  * [[markup.html.form.DateTimePicker]] Integration of [bootstrap-datetimepicker](http://eonasdan.github.io/bootstrap-datetimepicker)
  * [[markup.html.nav]] Dynamic navigation bars
  * [[markup.html.panel.AlertPanel]] Alert panels
  * [[markup.html.panel.FeedbackPanel]] `FeedbackPanel` that renders messages as bootstrap `Alert` boxes

* **AJAX**
  * [[ajax.markup.html.dialog.form.AjaxFormDialog]] AJAX responsive form within a modal dialog
  * [[ajax.markup.html.dialog.form.AjaxButtonRadioChoice]] A button group that allows single-choice selection in Forms
  * [[ajax.markup.html.dialog.form.AjaxEnumRadioChoice]] `AjaxButtonRadioChoice` that is bound to an enum
  * [[ajax.markup.html.link.IndicatingButton]] Button that shows an indication text while it performs an AJAX action

* **Behaviors**
  * [[behavior.ButtonBehavior]] `CssClassNameAppender` that uses the `Buttons` constants to add bootstrap button CSS to containers

* **Model**
  * [[model.ButtonCssClassNameModel]] Provides CSS classes for bootstrap buttons similar to `ButtonBehavior`

Behaviors
---------

* [[behavior.CssClassNameAppender]] An `AttributeAppender` for the html `class` attribute
* [[behavior.FrontendDependencyBehavior]] Behavior to conveniently add `ResourceReference`s to headers

Models
------

* [[model.PropertyConvertingModel]] Model that converts a model property value into some other type
* [[model.CssClassNameProvidingModel]] Wraps an ICssClassNameProvider to return its cssClassName

Utilities
---------

The `org.cdlflex.ui.util` package contains a variety of helpful utilities for developing with Wicket.

* [[utils.compare]] Different `Comparator` implementations used with Wicket Models
* [[utils.convert]] Different re-usable `IConverter` implementations
* [[utils.convert.date]] Converters for different date formats (e.g. java `SimpleDateFormat` to [momentjs](http://momentjs.com) formats)