<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Document</title>
    <script type="text/javascript">
        
        var user;
        var cardeck = [];
        var cardModel = ['♠','♣','♥','◆'];
        var users = [];

        
        
        function cardSelector(){
            var rcard = Math.floor(Math.random() * cardeck.length); //카드랜덤으로 뽑는것
            users.unshift(cardeck[rcard]); //랜덤으로 뽑은애를 users로 보냄
            cardeck.splice(rcard,1); //splice 삭제 recard 뽑힌 카드 삭제, 숫자로 삭제위치지정
        }                           //(6,2)면 0123456번째 랜덤숫자 삭제하고 1,2번째에있는(01234567위치)것까지삭제
       
        
        function addUser(){
            user = prompt('사용자 수를 입력하세요');
        }
        
        function cardMaker(){
            cardeck = [];
            for(i=0; i<4; i++){
                for(j=1; j<=13; j++){   
                 if(j==1) cardeck.push(cardModel[i]+"A");
                 else if(j==11) cardeck.push(cardModel[i]+"J");
                 else if(j==12) cardeck.push(cardModel[i]+"Q");
                 else if(j==13) cardeck.push(cardModel[i]+"K");
                 else cardeck.push(cardModel[i]+j)     
                // switch(j){
                //     case 1 :
                //         cardeck.push(cardModel[i]+"A");
                //         break;
                //     case 11 :
                //         cardeck.push(cardModel[i]+"J");
                //         break;
                //     case 12 :
                //         cardeck.push(cardModel[i]+"Q");
                //         break;
                //     case 13 :
                //         cardeck.push(cardModel[i]+"K");
                //         break;    
                //     default:
                //         cardeck.push(cardModel[i]+j);
                //         break;    
                //          }
              }
            }
        }
        
        
        function checkvalue(){
            console.log("현재 등록된 사용자 수:"+user);
            console.log(cardeck);
            console.log(users);
        } 
        
        
        
    </script>
</head>
<body>
    <button type=button onclick=addUser()>게임참여자 입력</button>
    <button type=button onclick=cardMaker()>카드생산</button>
    <button type=button onclick=checkvalue()>데이터확인</button>
    <button type=button onclick=cardSelector()>카드나눠주지</button>
</body>
</html>