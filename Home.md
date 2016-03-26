Welcome to the Simly wiki!
1- Hello World Application:
`use java.lang.*;`
`sub say : void {`
`System->out->println[ #0 ];`
`}`
`Main{`
`my $life % <- { `
`Games		=> ['Street Fights' , 'The King of Fighters', 'GTA'],`
`Programming	=> ['AEL', 'Perl', 'Java'] , `
`Hacking		=> 'Just For Fun ;)' `
	`};`
`say[ + '`Language, ' $life\Hacking '`' ];`