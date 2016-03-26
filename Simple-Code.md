# Hello World! First program:

`use java.lang.*;`

`sub say : void {`
	`System->out->println[ #0 ];`
`}`

`main{`
	`my $life % <- { `
		`Games		=> ['Street Fights' , 'The King of Fighters', 'GTA'],`
		`Programming	=> ['Alef++', 'Perl', 'Java'] , `
		`Hacking		=> 'Just For Fun ;)' `
	`};`
		
	`say[ + '`Language, ' $life\Hacking '`' ];`

