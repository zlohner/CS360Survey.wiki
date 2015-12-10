There are three collections in the database.

***

## Accounts

`{
	_id: 12345,
	name: 'bobsurvey',
	pass: '1234123412341234',
	token: '12341234'
}`

An account consists primarily of a username and hashed password, which uses the blowfish algorithm. We could store email addresses and other information, but to make registration efficient we've left everything else out. We also generate a random token for quickly authenticating requests within a session.

## Surveys

`{
	_id: 12345,
	owner: 12345,
	published: false,
	closed: false,
	name: 'A Quick Questionaire',
	questions: [
		{
			type: 'text',
			prompt: 'What is your name?'
		},
		{
			type: 'number',
			prompt: 'How old are you?',
			min: 0,
			max: 100
		}
	]
}`

A survey contains the ID of the account which created it, it's status (whether it's editable or not, and whether or not it's accepting new responses), a title, and the list of questions. Since the order of questions matters, we use an array to store them. Then we use an object for each question which always has a "type" field then has other fields based on the type. This system makes the question types very extensible; adding support for new types of questions doesn't require a change in the database.

## Responses

`{
	_id: 12345,
	survey: 12345,
	timestamp: '12/2/2015 20:40:00',
	data: [
		'Bob',
		34
	]
}`

Each response is linked to its survey by ID. They are automatically marked with a timestamp, and otherwise contain only answers to each question. As with the questions on the survey, the response data is simply an array, with each element corresponding to a question. The type of elements in this array, and their formats, depend on the question type. For example, entries for a text field are strings, but entries for a more complicated question type could be generic objects. Again, the database design is independent of the type of questions supported.