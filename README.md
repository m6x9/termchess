# termchess
Chess in the terminal, for larping purposes.
Install

Grab the file for your distro from the Releases page.

Debian, Ubuntu, Mint

sudo apt install ./termchess_1.0.0_all.deb

Fedora

sudo dnf install ./termchess-1.0.0-1.noarch.rpm

Arch

rm -rf termchess-arch
tar xzf termchess-arch.tar.gz
cd termchess-arch
makepkg -si
termchess -s 3
Play
termchess

You get White by default. Some options:

Option	What it does
-b	play Black
-l 1, -l 2, -l 3	how hard the computer tries (2 is the default)
-2	two players, one keyboard
-a	plain letters, for terminals that mangle the pieces

Type moves like e2e4 or Nf3, whichever you're used to.

While playing you can also type:

moves e2 to see where a piece can go
hint if you're stuck
undo when you hang your queen
flip to turn the board around
save to write the game to game.pgn
help or quit
