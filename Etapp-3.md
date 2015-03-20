## Lisatud võtted

### Tehnilised võtted

***

* **Andmebaasi salvestamine:** 

     _TrainingsController.php failis createTag() funktsioon:_
```
	private function createTag($tagName)
	{
		$created_at = date('Y-m-d H:i:s');
		DB::statement('
				INSERT INTO tags (name, created_at, updated_at) 
				VALUES ("'.$tagName.'", "'.$created_at.'", "'.$created_at.'");
			');
		$id = DB::select('
				SELECT DISTINCT id 
				FROM tags 
				WHERE name = "'.$tagName.'"
			')[0]->id;

		return $id;
	}
```
* **Andmebaasist andmete küsimine:**

     _AdminController.php failis getTrainingsWithUsers() funktsioon:_

```
	private function getTrainingsWithUsers() {
		$trainingsWithUser = array();
		$trainingsWithUser = DB::select(
			'SELECT 
				trainings.id as id, 
				trainings.title,
				trainings.confirmed,
				trainings.description,
				trainings.aadress,
				users.id as owner_id, 
				users.name as owner
			FROM users
			INNER JOIN trainings
			ON users.id=trainings.user_id
		');

		return $trainingsWithUser;
	}
```

* **Andmebaasist agregeeritud andmete küsimine:**

    _AdminController.php failis funktsioon:_
```
	private function getUsersWithNrOfTrainigs() {
		$usersWithTrainings = array();
		$usersWithTrainings = DB::select(
			'SELECT
				users.id,
				users.name,
				users.email,
				users.fb_id,
				users.g_id,
				users.role,
				COUNT(trainings.id) as training_count
			FROM trainings
			LEFT JOIN users
			ON trainings.user_id=users.id
			GROUP BY id
		');

		return $usersWithTrainings;
	}
```

* **Javascript-ga lehel muudatuste tegemine vastusena kasutaja tegevustele**

    _Lehel avaneb javascripti abil sisselogimise kast._

    _Treeningu lisamisel/muutmisel on mugavdatud javascripti abil select input'i, et kasutajal oleks võimalikult mugav valida oma treeningule vastavad märksõnad._

### Funktsionaalne käideldavus:

***

* **Autentimine**

    _Kasutaja saab sisse logida/registreeruda nii facebooki kui google kontoga._

* **AJAX kasutamine**

    _Sisselogimisaknas käib kasutaja ja serveri vaheline suhtlus AJAX'i abil. Kuna saadame ja võtame vastu infot vähesel määral, siis kasutame selleks JSON'i._

    _Kõik ise kirjutatud javascript on resources/js/loginBox.js failis._