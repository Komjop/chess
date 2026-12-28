Lichess Checkmate-Pattern Practice — for the PGN replay trainer (Komjop/chess)
=============================================================================

WHAT THIS IS
  19 practice folders, one per checkmate pattern, 110 puzzles each (2,090 total),
  plus a merged games.json. Drop all files into the repo ROOT (same place as
  games.json / sicilian.pgn). Then overwrite games.json with the one here.

SOURCE
  Lichess puzzle database (https://database.lichess.org). Each [Site] header is
  the real game link. Puzzles licensed CC0 by Lichess.

HOW EACH PUZZLE WAS CONVERTED (so it fits your "I find my moves" flow)
  Lichess stores the FEN as the position BEFORE the opponent's move.
  - Moves[0] (opponent's move) is applied to that FEN, so the SOLVER is to move.
  - The resulting position goes in [FEN]; the solver's color = side to move there.
  - Solution = Moves[1..], written as SAN movetext.
  So in the app you pick the side shown in the header ("White to move" /
  "Black to move"); the app auto-plays the replies and you find the mate.

SELECTION
  Biased to strong games: every puzzle is tagged master or masterVsMaster on
  Lichess (all 19 patterns had far more than 110 such puzzles, so no rating
  top-up was needed). Within each file, puzzles are sorted by Popularity, then
  Rating. Deduplicated by PuzzleId.

VALIDATION (python-chess)
  Every puzzle was checked: FEN legal, side-to-move = solver color, all solution
  moves legal, final move is checkmate, and the stated "mate in N" matches the
  real solver-move count. 0 of 2,090 failed. Re-parsed with the app's own
  splitGames() logic to confirm each file yields exactly 110 games.

HEADERS PER PUZZLE
  [Event "<Pattern> Mate — Lichess puzzle <Id> — <Color> to move"]
  [Site  "<real game URL>"]
  [White "<Color> to move · mate in N"]   (shows as the item name in the app)
  [Black "rated <R> · pop <P>"]
  [Result "*"] [SetUp "1"] [FEN "<position, solver to move>"]

FILES (ordered by how common the pattern is)
  mate-back-rank.pgn      Mate: Back-rank
  mate-pillsbury.pgn      Mate: Pillsbury's
  mate-opera.pgn          Mate: Opera
  mate-smothered.pgn      Mate: Smothered
  mate-epaulette.pgn      Mate: Epaulette
  mate-hook.pgn           Mate: Hook
  mate-corner.pgn         Mate: Corner
  mate-swallowtail.pgn    Mate: Swallowtail
  mate-triangle.pgn       Mate: Triangle
  mate-arabian.pgn        Mate: Arabian
  mate-anastasia.pgn      Mate: Anastasia's
  mate-morphy.pgn         Mate: Morphy's
  mate-blind-swine.pgn    Mate: Blind Swine
  mate-kill-box.pgn       Mate: Kill Box
  mate-dovetail.pgn       Mate: Dovetail
  mate-boden.pgn          Mate: Boden's
  mate-double-bishop.pgn  Mate: Double Bishop
  mate-vukovic.pgn        Mate: Vukovic
  mate-balestra.pgn       Mate: Balestra
