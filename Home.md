# Dokumentation Textanalyse-Werkzeuge-Projekt von Thomas Jagla, 3015634:

### Thema: Evaluation von deutschen Bewertungen (durch Bestimmung von Tendenzen) mit Fokus auf Online-Bewertungsportalen

### Beinhaltete Dateien:
* OpinionReader.java
* OpinionEvaluatorPipeline.java
* OpinionEvaluator.java
* EvaluationTendency.java
* EvaluationTendency_Type.java
* EvaluationTendency.xml
* OpinionEvaluatorTest.java
* OpinionEvaluatorBaselineTest.java
* OpinionEvaluatorTrainingTest.java
* OpinionEvaluatorIndependentTest.java
* positiveOpinions.txt
* neutralOpinions.txt
* negativeOpinions.txt
* positiveWords.txt
* neutralWords.txt
* negativeWords.txt
* positiveIndependentOpinions.txt
* neutralIndependentOpinions.txt
* negativeIndependentOpinions.txt

### Hauptbestandteil:

OpinionEvaluator.java, ein Annotator, der als Input einen zu evaluierenden Text(JCas-Document-Text) und drei Dateien mit Schlüsselwörtern zur Evaluation erhält. Die drei Dateien erhalten Schlüsselwörter mit positiven, neutralen und negativen Wörtern, bzw. Zeichenketten mit ihrer zugehörigen Gewichtung. Der Annotator weist dem Text eine Wert von -1(Negativ), 0(Neutral) oder 1(Positiv) zu und speichert diesen im Typ EvaluationTendency.


### Funktionsweise:

