# Tiny Spreadsheet: a perfect score that still lost

I scored a perfect 1,000,000 on a tiny spreadsheet competition — and
finished #7,188 out of 9,594.

The spreadsheet engine itself is 6.7 KB of TypeScript: a formula parser,
cell references, ranges, functions, all ten test cases passing. The
problem was never correctness. The tie-break was size, and my 8,203-byte
entry sat 9.4x above the winner's 868 bytes.

Lesson, written down so I don't repeat it: in size-tie-break score
competitions, start with Brotli packing and a ~1,100-byte budget for the
prize zone. A perfect score is table stakes; bytes are the game.

Code: github.com/iamfanto666/tiny-spreadsheet
