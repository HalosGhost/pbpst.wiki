Welcome to the pbpst wiki!

To batch remove pastes from the database, one can run a simple command: 

`#THIS WILL DELETE ALL ALL OF YOUR PASTES!`

`for i in $(pbpst -Dq '' | awk '{ print $1 }'); do pbpst -Ru "$i"; done`

