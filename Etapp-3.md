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

* **Päringute arvu ja mahu piiramine**

    _Lehe optimeerimiseks ja kiiremaks tegemiseks kasutasime järgmiseid võtteid:_
* _Pildifailide kompressimine, vähendamine._
* _Javascripti failide vähendamine ja konsentreerimine üheks failiks, et vähendada päringute arvu ja mahtu. Javascripti failid kokku pandud kasutades tööriista gulp._
* _Cssi failide vähendamine ning konsentreerimine üheks failiks, samuti kasutades gulp'i._
* _.htaccess failis määratud failide aegumistähtajad ja tüübid:_
```
    ExpiresActive On
    ExpiresByType image/jpg "access 1 year"
    ExpiresByType image/jpeg "access 1 year"
    ExpiresByType image/gif "access 1 year"
    ExpiresByType image/png "access 1 year"
    ExpiresByType text/css "access 1 month"
    ExpiresByType text/html "access 1 month"
    ExpiresByType application/pdf "access 1 month"
    ExpiresByType text/x-javascript "access 1 month"
    ExpiresByType application/x-shockwave-flash "access 1 month"
    ExpiresByType image/x-icon "access 1 year"
    ExpiresDefault "access 1 month"
```
* _Google mapsi kaart laadima alles siis kui muu leht on laetud.

_Enne muudatusi:_

![Aeglane google desktop](https://github.com/martinappo/veebirakendus2015/blob/master/protot%C3%BC%C3%BCp/performance_poor_google_desktop.JPG)

![Aeglane google mobiil](https://github.com/martinappo/veebirakendus2015/blob/master/protot%C3%BC%C3%BCp/performance_poor_google_mobile.JPG)

![Aeglane pingdom](https://github.com/martinappo/veebirakendus2015/blob/master/protot%C3%BC%C3%BCp/performance_poor_pingdom.JPG)

_Pärast muudatusi:_

![Kiire google desktop](https://github.com/martinappo/veebirakendus2015/blob/master/protot%C3%BC%C3%BCp/performance_good_google_desktop.JPG)

![Kiire google mobiil](https://github.com/martinappo/veebirakendus2015/blob/master/protot%C3%BC%C3%BCp/performance_good_google_mobile.JPG)

![Kiire pingdom](https://github.com/martinappo/veebirakendus2015/blob/master/protot%C3%BC%C3%BCp/performance_good_pingdom.JPG)