# Exemple del us de les sentencies.

### Imaginem que tenim una base de dades de menjar amb una taula per a cada tipus de menjar

public function getFruites(){
     $sql="SELECT * FROM fruites";
     //aquesta sentencia es la de preparacio i execucio
     $this->query($sql);
     $res=$this->execute();
     if($res){
     $result=$this->resultset();
     }else {  $result=null;}
   	return $result;
     }

}
