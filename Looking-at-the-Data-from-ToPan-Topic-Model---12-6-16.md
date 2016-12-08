The following topic model was run on the newest ToPan software as of 12/6/16. It was k=15, with 5000 iterations.

We downloaded the theta table, in the interest in trying to see if there was any pattern to how the various topics related to the type of scholia it appeared in.

For the purposes of this analysis, we only looked at the scholia which had a strength of relationship above a 0.9. First in our analysis was just to see what topics had the highest number of scholia strongly relate to the topic of interest.

- Topic 1:  160
- Topic 2:  64
- Topic 3:  72
- Topic 4:  165
- Topic 5:  93
- Topic 6:  149
- Topic 7:  75
- Topic 8:  225
- Topic 9:  58
- Topic 10: 58
- Topic 11: 48
- Topic 12: 55
- Topic 13: 71
- Topic 14: 64
- Topic 15: 61

##Topics with human-readable labels based on the top 25 most significant words per topic, with a λ=0.6

- Topic 1: ὀξύνω τόνος βαρύνω περισπάω λήγω φυλάσσω συλλαβή ἀσκαλωνίτης  (Grammar, specifically accent)
- Topic 2: ζεύς πόλις παῖς θυγάτηρ μήτηρ πατήρ ποσειδῶν ἀπόλλων γεννάω ὑίος (Gods and familial relationships)
- Topic 3: πρότερος δεύτερος ὔστερος πρῶτος θεάω ἀχιλλεύς φοῖνιξ αἴας πόλεμος τιμέω (Heroes, war, honor, and order- almost junk). When λ = 0.4 however we get more focus on similarity and difference and less on the heroes. Overall we would say this is a topic on confrontation (war, opposition, etc.)
- Topic 4: διασταλτέον βραχύς λόγος στικτέον ἑξῆς στίχος συνάπτω τέλειος συναπτέον στίζω (Grammar, spec. punctutation)  
- Topic 5: δέω and ψυχάζω are definitely words that should not be as significant as they are, but seem to parses from δέ and ψυχή, respectively. So this category is most likely junk, having been skewed by δέ/δέω, but even still words like οἰκεῖος ψυχή ἐσθίω ἔδω ὕλη πίνω τροφή are all things that are necessary for human life? So... if forced to give a label, Human necessities   
- Topic 6:(at λ = 0.4) ζηνόδοτος γράφος γράφω ἀθετέω ἑλένη ἀλέξανδρος (Alexandria?) ἀριστοφάνης στίχος ἀστερίσκος βάρβαρος φανερός τρεῖς (So, aside from Helen and Paris, this is very clearly an editor's topic, sans Aristarchus)
- Topic 7: ναῦς πάτροκλος ἕκτωρ εὐριπίδης φρυγία πύργος σαρπηδών (kind of a junk topic, hero's names, ships and their many possible parses, overall this is dataset skewed by the complexity of the word ναῦς) 
- Topic 8: ἀρίσταρχος χωρίς πλείων διχῶς γράφω ἀριστοφάνης δίδυμος ἄλλος ζηνόδοτος ὑπόμνημα ἀριστάρχειος (Clear editor's topic, specifically focusing on Aristarchus and how he differs from the rest)
- Topic 9: ὅμηρος χράω νέος νεώτερος ἄρης φόβος φυγή ἀνδρεῖος θῆλυς ποιητής (What it means to be Homeric, but not the clearest)
- Topic 10: ταχύς ἴδη ἡμέρα ὁδός κύων ἄνεμος χρόνος λευκός κόμη (Fast things and time? Definitely being skewed by the different parses of ἴδη 
- Topic 11: ψιλόω δασύνω ψιλός ἵστημι ἴσος ποταμός μέλλω ὕπνος  (based on the first 10 or so words, this topic appears to be about grammar, specifically breathing marks. As it goes on, it becomes a little less clear.)
- Topic 12: πεδίον μάχη θεῖος μέσος τεῖχος ὀδύσσειος τόπος  θώραξ πίπτω τόξον (This seems to be an only sort of clear battle topic, with the exception of the Odyssey, with more emphasis on location of battle)
- Topic 13: βοῦς βοάω ἀσπις περικεφαλαία καρδία χάλκεος πληγή λαμπρός νεφέλη πλήσσω (This seems to be another battle topic, this one a bit clearer, with more focus on armor and phyiscal combat, except it is skewed by the many ways to parse βοῦς/βοή 
- Topic 14: γαῖα ἴλιος πῦρ οὐρανος πυρός λίθος ὄλυμπος ἀήρ νέφος δεσμός (Overall this seems to be an element topic, with the exception Ilium ,so perhaps this is the backdrop of the Iliad. The words become less clear towards the bottom) 
- Topic 15: κύριος πρόθεσις ἐπίθετος νεκρός πείθω ὁρμάω (The first words hint at a formula of discussing name and epithets and various syntactical arrangement. After ten words though, it gets a little odd, seems to be skewed by how ὁμοῦ ὅμως  are parsed

First most strongly correlated scholion in each topic is from the main scholia. Now for a breakdown:

###Topic 1: Grammar, Accentuation

- Main Scholia: 124 (77.5%)
- Intermarginal: 17 (10.6%)
- Interior: 16 (10%)
- Interlinear: 3 (1.9%)
- Exterior: 0 

###Topic 2: Gods and familial relationships

- Main Scholia: 36 (56.3%)
- Intermarginal: 9 (14.1%)
- Interior: 7 (10.9%)
- Interlinear: 12 (18.8%)
- Exterior: 0

###Topic 3: Confrontation, War, Opposition

- Main Scholia: 41 (56.9%)
- Intermarginal: 7 (9.7%)
- Interior: 11 (15.3%)
- Interlinear: 12 (16.7%)
- Exterior: 1 (1.4%)

###Topic 4: Grammar, punctuation

- Main Scholia: 84 (50.9%)
- Intermarginal: 42 (25.5%)
- Interior: 30 (18.2%)
- Interlinear: 9 (5.5%)
- Exterior: 0

###Topic 5: Human necessities (food, water, etc.)

- Main Scholia: 47 (50.5%)
- Intermarginal: 19 (20.4%)
- Interior: 11 (11.8%)
- Interlinear: 16 (17.2%)
- Exterior: 0

###Topic 6: Editors without Aristarchus

- Main Scholia: 47 (31.5%)
- Intermarginal: 69 (46.3%)
- Interior: 27 (18.1%)
- Interlinear: 4 (2.7%)
- Exterior: 2 (1.3%)

###Topic 7: Junk topic (skewed by skips)

- Main Scholia: 20 (26.7%)
- Intermarginal: 25 (33.3%)
- Interior: 16 (21.3%)
- Interlinear: 12 (16%)
- Exterior: 2 (2.7%)

###Topic 8: Aristarchus topic!

- Main Scholia: 36 (16%)
- Intermarginal: 133 (59.1%)
- Interior: 52 (23.1%)
- Interlinear: 4 (1.8%)
- Exterior: 0

###Topic 9: Homericity

- Main Scholia: 32 (55.2%)
- Intermarginal: 7 (12.1%)
- Interior: 8 (13.8%)
- Interlinear: 11 (19.0%)
- Exterior: 0

###Topic 10: Fast things and Time

- Main Scholia: 21 (36.2%)
- Intermarginal: 13 (22.4%)
- Interior: 12 (20.7%)
- Interlinear: 11 (19.0%)
- Exterior: 1 (1.7%)

###Topic 11: Grammar, breathing marks

- Main Scholia: 29 (60.%)
- Intermarginal: 5 (10.4%)
- Interior: 7 (14.6%)
- Interlinear: 6 (12.5%)
- Exterior: 1 (2.1%)

###Topic 12: Location of Battle

- Main Scholia: 29 (52.7%)
- Intermarginal: 14 (25.5%)
- Interior: 8 (14.5%)
- Interlinear: 4 (7.2%)
- Exterior: 0

###Topic 13: Battle: Armor and physical combat

- Main Scholia: 39 (54.9%)
- Intermarginal: 8 (11.3%)
- Interior: 7 (9.9%)
- Interlinear: 16 (22.5%)
- Exterior: 1 (1.4%)

###Topic 14: Backdrop of the Iliad/ Elements of the Earth

- Main Scholia: 26 (40.6%)
- Intermarginal: 13 (20.3%)
- Interior: 16 (25%)
- Interlinear: 9 (14.1%)
- Exterior: 0 

###Topic 15:Names, epithets, and Syntax

- Main Scholia: 30 (49.2%)
- Intermarginal: 12 (19.7%)
- Interior: 7 (11.5%)
- Interlinear: 12 (19.7%)
- Exterior: 0 

Just for a reference sake, here is the breakdown of scholia as they occur in the Venetus A. Largely, it should be unsurprising that main scholia seem to predominate the various topics. Thus the topics, like 6, 7, and 8, where it is not the most dominate topic are of definite interest!

In the scholia there are:
- main scholia: 3597 (45.3%)
- intermarginal scholia: 1219 (15.4%)
- interior scholia: 819 (10.3%)
- interlinear scholia: 2067 (26.0%)
- exterior scholia: 233 (2.9%)

In total there are 7938 scholia (this data excluded any msALater scholia).
