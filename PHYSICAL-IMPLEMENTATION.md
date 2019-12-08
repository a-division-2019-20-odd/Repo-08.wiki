# SPRINT 1

***
### 1. BUILDING PHASE

***

* **SUB-SYSTEM NAME**

                                                    INSERTION + DISPENSION
    
***

* **FABRICATION PLAN**   

DESIGN OF THE CONVEYOR IS DONE IN AUTODESK INVENTOR AND IS BROUGHT INTO REALITY BY LASER CUTTING MACHINE. FOR THE BELT, WE HAVE USED THE PLASTERS WHICH ARE EASILY AVAILABLE IN MEDICAL STORES. A DC MOTOR IS FIXED AT THE BEGINNING OF THE CPNVEYER AND IT IS RUN WITH A HELP OF A 12V-2A BATTERY.

***
  
* **INTERACTION ASPECT DETAILS**        

| INTERACTIONS | PRESENCE ( YES ) OR ABSENCE ( NO ) |
|--------------|------------------------------------|
| ENERGY|YES |
| MATERIAL | YES|
| DATA | NO|
| SPATIAL |NO |
***

* **PROGRAM**   
  
void setup()     
{     
  pinMode(11,OUTPUT);      
  pinMode(12,OUTPUT);      
}         
void loop()      
{       
  digitalWrite(11,HIGH);       
  digitalWrite(12,LOW);             
}       

***


* **BUILT SUB-SYSTEM IMAGE**     

![](https://github.com/a-division-2019-20-odd/Repo-08/blob/master/WhatsApp%20Image%202019-11-25%20at%2019.23.00.jpeg)
***

### 2.TESTING PHASE

***

* **FUNCTIONALITY TEST REPORT**      

THE CONVEYOR IS SUCCESSFULLY INTEGRATED AND PERFORMS WELL.
***

    
* **INTEGRATION TEST RESULTS**   

                                                           SUCCESS
***
   
* **PERFORMANCE TEST RESULTS**     

                                                           SUCCESS
***

# SPRINT 2

***

### 1. BUILDING PHASE

THE SIDE FORMATION IS A SUBSYSTEM WHERE THE PAPER IS FOLDED TO FORM SIDES AND ONE SIDE OVERLAPS THE OTHER WHEN BOTH THE SIDES ARE GLUED. FOR BOTH THE SIDES, 2 DC MOTORS ARE USED AND FOAM SHEETS ARE USED TO FOLD THE PAPER. DIRECT POWER SUPPLY IS GIVEN TO BOTH THE RELAY MODULES OF DC MOTORS. FOR GLUEING, SERVO MOTOR WAS USED WHICH WOULD OPEN THE GUM BOTTLE AND CLOSE AT PERFECT DELAY TIME.       


***

* **SUB-SYSTEM NAME**     

                                                         SIDE FORMATION

***

* **FABRICATION PLAN**

***

* **INTERACTION ASPECT DETAILS**

| INTERACTIONS | PRESENCE ( YES ) OR ABSENCE ( NO ) |
|--------------|------------------------------------|
| ENERGY|YES |
| MATERIAL | YES|
| DATA | NO|
| SPATIAL |YES |
***
* **PROGRAM**
void setup()           
{                    
  pinMode(5,OUTPUT);             
  pinMode(6,OUTPUT);               
  pinMode(7,OUTPUT);                
  pinMode(8,OUTPUT);             
  pinMode(1,INPUT);           
  Serial.begin(9600);               
}                        
               
void loop()             
{                              
    digitalWrite(5,HIGH);              
    digitalWrite(6,LOW);              
    delay(1000);            
    digitalWrite(5,LOW);           
    digitalWrite(6,HIGH);             
    delay(1000);           
    digitalWrite(5,LOW);         
    digitalWrite(6,LOW);           
    digitalWrite(7,HIGH);               
    digitalWrite(8,LOW);          
    delay(1000);          
    digitalWrite(7,LOW);          
    digitalWrite(8,HIGH);          
    delay(1000);           
    digitalWrite(7,LOW);              
    digitalWrite(8,LOW);             
}         
***
* **BUILT SUB-SYSTEM IMAGE**     

![](https://github.com/a-division-2019-20-odd/Repo-08/blob/master/IMG20191126173743.jpg)
***

### 2. TESTING PHASE

***

* **FUNCTIONALITY TEST REPORT**       

THE SET-UP FOR SIDE FORMATION IS SUCCESSFULLY INTEGRATED AND PERFORMS WELL.
***

* **INTEGRATION TEST RESULTS**

                                                           SUCCESS
***

* **PERFORMANCE TEST RESULTS**

                                                           SUCCESS
***

# SPRINT 3

***

### 1.BUILDING PHASE       


THE BASE FORMATION IS A SUBSYSTEM WHERE THE PAPER IS FOLDED TO FORM BASE OF THE PAPER BAG AND THE BASE IS STAPLED. FOR THE BASE, 1 DC MOTOR IS USED AND FOAM SHEET IS USED TO FOLD THE PAPER. DIRECT POWER SUPPLY IS GIVEN TO THE RELAY MODULE OF DC MOTOR. 
***

* **SUB-SYSTEM NAME**

                                                          BASE FORMATION
***


* **FABRICATION PLAN**

***

* **INTERACTION ASPECT DETAILS**

| INTERACTIONS | PRESENCE ( YES ) OR ABSENCE ( NO ) |
|--------------|------------------------------------|
| ENERGY|YES |
| MATERIAL | YES|
| DATA | NO|
| SPATIAL |YES |
***

* **PROGRAM**

void setup()          
{                      
  pinMode(9,OUTPUT);                  
  pinMode(10,OUTPUT);       
  pinMode(2,INPUT);       
  Serial.begin(9600);                         
}                          
void loop()                
{                                 
    digitalWrite(9,HIGH);                
    digitalWrite(10,LOW);                
    delay(2500);              
    digitalWrite(10,HIGH);                  
    digitalWrite(9,LOW);               
    delay(2500);                 
    digitalWrite(9,LOW);              
    digitalWrite(10,LOW);
int var=digitalRead(2);      
    if(var==1)            
    {                        
      Serial.println(var);                 
    }            
    else if(var==0)            
    {                   
      Serial.println(var);               
    }                         
}                             
***

* **BUILT SUB-SYSTEM IMAGE**
![](https://github.com/a-division-2019-20-odd/Repo-08/blob/master/WhatsApp%20Image%202019-12-02%20at%209.21.27%20AM.jpeg)
***

### 2.TESTING PHASE

***

* **FUNCTIONALITY TEST REPORT**      

THE SET-UP FOR SIDE FORMATION IS SUCCESSFULLY INTEGRATED AND PERFORMS WELL.
***

* **INTEGRATION TEST RESULTS**

                                                            SUCCESS

***

* **PERFORMANCE TEST RESULTS**

                                                            SUCCESS

***
