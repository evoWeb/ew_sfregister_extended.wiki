# Extending the FE User Model for Extension SF Register

## Requierements:
need to install this 2 extensions
https://typo3.org/extensions/repository/view/sf_register/
https://typo3.org/extensions/repository/view/extender

Then Download this Extension as zip and place it as extension to your  typo3conf folder
or
`cd http/typoconf/ext
$ git clone https://github.com/evoWeb/ew_sfregister_extended.git ew_sfregister_extend `

## Before you Install also this extension in TYPO3 extension Manager:

**Info: (Apr. 2016): actually there are 3 issue that need to be fixed manually **
 
https://github.com/evoWeb/ew_sfregister_extended/issues/1
https://github.com/evoWeb/ew_sfregister_extended/issues/2
https://github.com/evoWeb/ew_sfregister_extended/issues/3

## Setup the localisation of the Field descriptions to your needs:

edit file: \ew_sfregister_extend\Resources\Private\Language\locallang_be.xml

`<label index="custom0">F.e. Mitgliedsnummer</label>
<label index="custom1">Status</label>
<label index="custom2">custom2</label>
<label index="custom3">custom3</label> ...`

## using fields in your Template
f.e.
http\fileadmin\template\ext\sf_register\Private\Templates\FeuserCreate\Form.html
and add your Fields. f.e. Status:

`<fieldset class="form-group" >
	<label for="custom1">
		Status
		<f:render partial="Required" section="Main" arguments="{field: 'custom1'}" />
	</label>
	<f:form.select class="form-control" id="custom1" property="custom1" options="{
		0: 'Bitte Wählen',
		student: 'Student',
		schueler: 'Schüler',
		angestellter: 'Angestellter',
		selbstaengig: 'Selbstängig'
	}" />
	<f:render partial="FieldError" section="Main" arguments="{for: 'user', field: 'custom1'}" />
</fieldset>`

Dont forget to update also the preview Tempalte or Skip Preview by changing the Action name from "preview" to "save" in the Create Template and to check if Database fields are created correctly (custom Fields are sometimes only varchar(1) instead of varchar(80). 

Clear TYPO3 Cache, best using the install Tool. 


  
