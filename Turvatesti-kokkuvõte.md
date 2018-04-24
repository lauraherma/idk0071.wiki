# SQL injection

Meie rakenduses ei lähe SQL injectionid läbi kuna kasutame JPA-d. Meie rakenduse arhitektuur on juba eos üles ehitatud Entity objektide peale, seega turvalisus oli meil kohe algusest peale mõttes. Samuti ei lisata meie rakenduses andmeid läbi URL-i vaid me kasutama selleks eraldi DataService klassi. Samuti Repositorydes kasutame JPQL puhul ainult parametriseeritud päringuid, seega võib lugeda, et SQL injectionid on võimatud.

# Kasutajate ligipääs

Kuna meie rakendus on alles MVP tasemel, siis meil ei ole veel kasutajaid. Seega ei saa hetkel veel testida, kas kasutajad saavad teineteise infole ligi. Kindlasti edasi arendades peab sellele tähelepanud pöörama. Kui oleksid kasutajad, siis oleks kindlasti vaja olla veendunud, et igal juuksuril on oma timetable ja et nad ei näeks teineteise kalendreid. Seda saab näha ainult admin.

# Muud turvalisuse aspektid

Kui oleme teinud juba kasutajad, siis tahame implementeerida selle, et parool peab olema piisavalt pikk ning sisaldama vähemalt 1 suurt tähte ja 1 numbrit. Seega soovime kindlustada, et ka kasutajate enda poolt oleks nende andmed kaitstud turvaliselt.

