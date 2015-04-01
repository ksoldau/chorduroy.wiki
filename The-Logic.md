####How we're relating numbers to notes. 
This is just for our implementation of each note. It's not strictly related to music theory.

* Note | NoteNum
* A  | 0
* A# | 0.5
* B  | 1
* C  | 1.5
* C# | 2
* D  | 2.5
* D# | 3
* E  | 3.5
* F  | 4
* F# | 4.5
* G  | 5
* G# | 5.5  

The intervals (1 semitone = 0.5 for our logic)
* minor third (m3) = 3 semitones
* major third (M3) = 4 semitones
* diminished fifth (d5) = 6 semitones
* perfect fifth (P5) = 7 semitones
* minor sixth (m6) = 8 semitones 

## Triad Chords: diminished, minor, major, augmented
* diminished = two minor thirds 
    * MusTh: root, m3, d5
    * Us: (0, 1.5, 3) + NoteNum
* minor = minor third then major third 
    * MusTh: root, m3, P5
    * Us: (0, 1.5, 3.5) + NoteNum
* major = major 3rd then minor 
    * MusTh: root, M3, P5 
    * Us: (0, 2, 3.5) + NoteNum
* aug = major 3rd then major 3rd 
    * MusTh: root, M3, m6
    * Us: (0, 2, 4) + NoteNum