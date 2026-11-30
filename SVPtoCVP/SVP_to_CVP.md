# Αναγωγή από το SVP στο CVP

Έστω ότι δίνεται μια βάση

$$B=(\mathbf{b}_1,\ldots,\mathbf{b}_n)$$

του πλέγματος

$$L=L(B)=\Big\lbrace\sum_{k=1}^{n} z_k \mathbf{b}_k : z_k\in\mathbb{Z}\Big\rbrace.$$

Θα δείξουμε ότι μπορούμε να βρούμε (ένα) μικρότερο διάνυσμα του $L-\lbrace {\bf{0}} \rbrace$, χρησιμοποιώντας $n$ κλήσεις σ'έναν CVP-oracle. Δηλ. ένα αλγόριθμο που επιλύει το CVP σε πολυωνυμικό χρόνο.

## Κατασκευή των πλεγμάτων

Για κάθε $i\in \lbrace1,\ldots,n\rbrace$, διπλασιάζουμε το $i$-οστό διάνυσμα της βάσης:

$$
B_i=(\mathbf{b}_1,\ldots,\mathbf{b}_{i-1},2\mathbf{b}_i,\mathbf{b}_{i+1},\ldots,\mathbf{b}_n),
\qquad L_i=L(B_i).
$$

Καλούμε το oracle CVP με πλέγμα $L_i$ και στόχο $\mathbf{b}_i$. Αν η απάντηση είναι το πλησιέστερο διάνυσμα $\bf{v}_i\in L_i$, ορίζουμε

$$
\mathbf{u}_i=\mathbf{v}_i-\mathbf{b}_i.
$$

Το $\mathbf{u}_i$ ανήκει στο αρχικό πλέγμα $L$: οι συντελεστές του $\mathbf{v}_i$ ως προς τη βάση $B$ είναι ακέραιοι και ο συντελεστής του $\mathbf{b}_i$ είναι άρτιος. Αφαιρώντας το $\mathbf{b}_i$, ο συντελεστής του γίνεται περιττός, ενώ οι υπόλοιποι παραμένουν ακέραιοι. Επομένως, $\mathbf{u}_i\in L$ και $\mathbf{u}_i\ne 0$.

## Αλγόριθμος

1. Για κάθε $i=1,\ldots,n$:
   - κατασκεύασε το $B_i$, αντικαθιστώντας το $\mathbf{b}_i$ με $2\mathbf{b}_i$,
   - υπολόγισε $\mathbf{v}_i\leftarrow{CVP}(L_i,\mathbf{b}_i)$,
   - θέσε $\mathbf{u}_i=\mathbf{v}_i-\mathbf{b}_i$ και $d_i=\lVert \mathbf{u}_i\rVert$.
2. Βρες δείκτη $j$ για τον οποίο το $d_j$ είναι ελάχιστο.
3. Επέστρεψε το $\mathbf{u}_j=\mathbf{v}_j-\mathbf{b}_j$.

## Ορθότητα

Έστω $\mathbf{w}$ ένα μικρότερο μη μηδενικό διάνυσμα του $L$, με

$$
\mathbf{w}=a_1\mathbf{b}_1+\cdots+a_n\mathbf{b}_n,\qquad a_k\in\mathbb{Z}.
$$

Τουλάχιστον ένας συντελεστής $a_j$ είναι περιττός. Διαφορετικά, όλοι οι συντελεστές θα ήταν άρτιοι και το $\mathbf{w}/2$ θα ήταν μη μηδενικό διάνυσμα του $L$ με μικρότερο μήκος, άτοπο.

Για αυτόν τον δείκτη $j$, το $\mathbf{w}+\mathbf{b}_j$ ανήκει στο $L_j$, επειδή ο συντελεστής του $\mathbf{b}_j$, $a_j+1$, είναι άρτιος. Άρα το $\mathbf{w}+\mathbf{b}_j$ είναι υποψήφιο διάνυσμα του $L_j$ για το CVP με στόχο το $\mathbf{b}_j$, και

$$
\lVert (\mathbf{w}+\mathbf{b}_j)-\mathbf{b}_j\rVert=\lVert \mathbf{w}\rVert=\lambda_1(L).
$$

Επειδή το oracle επιστρέφει πλησιέστερο διάνυσμα,

$$
\lVert \mathbf{u}_j\rVert
=\lVert \mathbf{v}_j-\mathbf{b}_j\rVert
\le \lVert (\mathbf{w}+\mathbf{b}_j)-\mathbf{b}_j\rVert
=\lambda_1(L).
$$

Όμως $\mathbf{u}_j$ είναι μη μηδενικό διάνυσμα του $L$, οπότε $\lVert \mathbf{u}_j\rVert \ge\lambda_1(L)$. Συνεπώς,

$$
\lVert \mathbf{u}_j\rVert=\lambda_1(L),
$$

και το $\mathbf{u}_j$ είναι (ένα) μικρότερο μη μηδενικό διάνυσμα του $L$. Εφόσον ο αλγόριθμος επιστρέφει το μικρότερο από τα $\mathbf{u}_1,\ldots,\mathbf{u}_n$, επιστρέφει επίσης ένα μικρότερο διάνυσμα (shortest vector).

## Συμπέρασμα

Η αναγωγή είναι ντετερμινιστική, διατηρεί τη διάσταση και χρησιμοποιεί $n$ κλήσεις σε oracle CVP. Επομένως, ένας αλγόριθμος που επιλύει το CVP μπορεί να χρησιμοποιηθεί για την επίλυση του SVP. Αποδείξαμε ότι το $SVP$ δεν είναι δυσκολότερο από το $CVP.$

**Σημείωση για προσεγγιστικές εκδοχές.** Αν ο oracle επιλύει το $\gamma$-προσεγγιστικό CVP, η ίδια κατασκευή επιστρέφει διάνυσμα $\mathbf{u}\in L-\lbrace {\bf{0}}\rbrace$ με $\lVert \mathbf{u}\rVert\le\gamma\lambda_1(L)$.
