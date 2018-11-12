## (테란 전략 봇 - 2) BasicBot 을 활용한 FastWraithBot

* 2018 알고리즘 경진대회는 BasicBot 프로젝트를 수정하여 봇 프로그램을 개발하는 것입니다.

* 짧은 시간내에 효과적으로 봇 프로그램을 개발하기 위해서는, 먼저 개발 방향과 개발 범위를 잘 수립한 후, BasicBot 에 대해 최소한만 추가/수정하여 개발하는 것을 권장합니다.

* 예시로써, BasicBot을 수정해서 Terran_FastWraithBot 을 개발해보겠습니다.


## 개발 환경 설정

1. Eclipse 를 실행시킵니다

1. Package Explorer 에서 fastWraithBot 프로젝트를 선택합니다

1. 메뉴 -> Run -> Run Configurations... -> 왼쪽 트리에서 Java Application 밑에 fastWraithBot 을 선택합니다

1. 오른쪽 Arguments 탭 -> Working Directory : Others 에 C:\StarCraft 를 입력합니다


## 개발 방향

1. 아군 종족 결정 : Terran

1. 게임 전략 : 언덕 입구를 막고 빠르게 2 스타포트에서 클로킹 레이스를 생산해서 공격하는 전략

## 개발 범위

1. 봇 이름 변경

1. 빌드 오더 입력

1. 공격 시작 조건 변경

## 1. 봇 이름 변경

* 프로젝트 이름을 Terran_FastWraithBot 으로 변경합니다.

## 2. 빌드 오더 입력

* StrategyManager 의 setInitialBuildOrder() 에서 다음의 빌드 오더를 빌드 큐에 초기값으로 입력하도록 수정하였습니다.

```java
(StrategyManager.java)

public void setInitialBuildOrder() {
		
		TilePosition firstSupply = null;
		TilePosition secondSupply = null;
		TilePosition firstBarrack = null;
		Config.BuildingSpacing = 0;
		Config.BuildingResourceDepotSpacing = 0;
		
		// 맵과 스타팅 포인트에 따라서 입구막을 좌표를 지정
		if(MyBotModule.Broodwar.mapFileName().equals("(4)CircuitBreaker.scx")){
			if(MyBotModule.Broodwar.self().getStartLocation().getX() == 117 &&
					MyBotModule.Broodwar.self().getStartLocation().getY() == 9){
				// 1시
				firstBarrack = new TilePosition(118,23);
				firstSupply = new TilePosition(122,23);			
				secondSupply = new TilePosition(125,23);	
			}
			else if(MyBotModule.Broodwar.self().getStartLocation().getX() == 7 &&
					MyBotModule.Broodwar.self().getStartLocation().getY() == 118){
				// 7시
				firstBarrack = new TilePosition(0,102);
				firstSupply = new TilePosition(4,102);
				secondSupply = new TilePosition(7,102);	
			}
			else if(MyBotModule.Broodwar.self().getStartLocation().getX() == 7 &&
					MyBotModule.Broodwar.self().getStartLocation().getY() == 9){
				// 11시
				firstBarrack = new TilePosition(0,24);
				firstSupply = new TilePosition(UnitType.Terran_Barracks.tileWidth(),24); 
				secondSupply = new TilePosition(7,24);	
			}
			else if(MyBotModule.Broodwar.self().getStartLocation().getX() == 117 &&
					MyBotModule.Broodwar.self().getStartLocation().getY() == 118){
				// 5시
				firstBarrack = new TilePosition(118,102);
				firstSupply = new TilePosition(122,102);
				secondSupply = new TilePosition(125,102);
			}
		}
		else if(MyBotModule.Broodwar.mapFileName().equals("(4)OverWatch.scx")){
			if(MyBotModule.Broodwar.self().getStartLocation().getX() == 117 &&
			   MyBotModule.Broodwar.self().getStartLocation().getY() == 7){
				// 1시
				firstBarrack = new TilePosition(104,15);
				firstSupply = new TilePosition(108,15);			
				secondSupply = new TilePosition(110,13);	
			}
			else if(MyBotModule.Broodwar.self().getStartLocation().getX() == 7 &&
					MyBotModule.Broodwar.self().getStartLocation().getY() == 117){
				// 7시
				firstBarrack = new TilePosition(16,112);
				firstSupply = new TilePosition(19,110);			
				secondSupply = new TilePosition(22,108);	
			}
			else if(MyBotModule.Broodwar.self().getStartLocation().getX() == 7 &&
					MyBotModule.Broodwar.self().getStartLocation().getY() == 7){
				// 11시
				firstBarrack = new TilePosition(11,17);
				firstSupply = new TilePosition(15,19); 
				secondSupply = new TilePosition(18,21);	
			}
			else if(MyBotModule.Broodwar.self().getStartLocation().getX() == 117 &&
					MyBotModule.Broodwar.self().getStartLocation().getY() == 117){
				// 5시
				firstBarrack = new TilePosition(106,105);
				firstSupply = new TilePosition(110,107);
				secondSupply = new TilePosition(113,108);
			}
		}
		
		// SCV 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		
		// Supply 건설
		BuildManager.Instance().buildQueue.queueAsLowestPriority(
				InformationManager.Instance().getBasicSupplyProviderUnitType(),
				firstSupply, true);
		
		// SCV 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		
		// Barrack 건설
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Barracks,
				firstBarrack, true);
		// SCV 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		
		// Gas Refinery 건설
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getRefineryBuildingType());
		
		// SCV 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		
		// Supply 건설
		BuildManager.Instance().buildQueue.queueAsLowestPriority(
				InformationManager.Instance().getBasicSupplyProviderUnitType(),
				secondSupply, true);
		
		// SCV 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		
		// Factory 건설
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Factory,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true); 
		
		// Marine 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		
		// SCV 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		
		// Starport 건설
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Starport,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true); 
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Starport,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true); 
		
		// SCV 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		
		// Supply 건설
		BuildManager.Instance().buildQueue.queueAsLowestPriority(
				InformationManager.Instance().getBasicSupplyProviderUnitType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);	
		
		// SCV 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);			
		
		// Wraith 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Wraith,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);		
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Wraith,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		
		// Starport Addon 건설
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Control_Tower, true);
		
		// SCV 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);		
		
		// Supply 건설
		BuildManager.Instance().buildQueue.queueAsLowestPriority(
				InformationManager.Instance().getBasicSupplyProviderUnitType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);	
		
		// SCV 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);		
		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);	
		
		// Cloaking 연구
		BuildManager.Instance().buildQueue.queueAsLowestPriority(TechType.Cloaking_Field, false);
		
		// Wraith 생산
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Wraith,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);		
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Wraith,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Wraith,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);		
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Wraith,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Wraith,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);		
		BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Wraith,
				BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
	}
```

## 3. 공격 시작 조건 변경

* Wraith 유닛 갯수가 12개가 넘어가면 공격을 개시합니다.

```java
(StrategyManager.java)

public void executeCombat() {
		// 공격 모드가 아닐 때에는 전투유닛들을 아군 진영 길목에 집결시켜서 방어
		if (isFullScaleAttackStarted == false) {
			Chokepoint firstChokePoint = BWTA.getNearestChokepoint(InformationManager.Instance()
					.getMainBaseLocation(InformationManager.Instance().selfPlayer).getTilePosition());
			Chokepoint SecondChokePoint = BWTA.getNearestChokepoint(InformationManager.Instance()
					.getSecondChokePoint(InformationManager.Instance().selfPlayer).getPoint());

			// Wraith가 6기 까지는 본진 언덕에서 방어
			if (MyBotModule.Broodwar.self().completedUnitCount(UnitType.Terran_Wraith) <= 6) {
				for (Unit unit : MyBotModule.Broodwar.self().getUnits()) {
					if (unit.getType() == UnitType.Terran_Wraith && unit.isIdle()) {
						commandUtil.attackMove(unit, firstChokePoint.getCenter());
					}
				}
			}

			// Wraith가 7기에서 11기 까지는 앞마당 앞에서 방어
			if (MyBotModule.Broodwar.self().completedUnitCount(UnitType.Terran_Wraith) > 6 &&
				MyBotModule.Broodwar.self().completedUnitCount(UnitType.Terran_Wraith) < 12) {
				for (Unit unit : MyBotModule.Broodwar.self().getUnits()) {
					if (unit.getType() == UnitType.Terran_Wraith && unit.isIdle()) {
						commandUtil.attackMove(unit, SecondChokePoint.getCenter());
					}
				}
			}

			// Wraith가 12기가 되면 총공격모드로 전환
			if (MyBotModule.Broodwar.self().completedUnitCount(UnitType.Terran_Wraith) >= 12) {
				if (InformationManager.Instance().enemyPlayer != null
						&& InformationManager.Instance().enemyRace != Race.Unknown && InformationManager.Instance()
								.getOccupiedBaseLocations(InformationManager.Instance().enemyPlayer).size() > 0) {
					isFullScaleAttackStarted = true;
				}
			}
			
			for (Unit wraith : MyBotModule.Broodwar.self().getUnits()) {
				// 건물은 제외
				if (wraith.getType().isBuilding()) {
					continue;
				}
				// 모든 일꾼은 제외
				if (wraith.getType().isWorker()) {
					continue;
				}

				if (wraith.getType() == UnitType.Terran_Wraith) {
					
					int enemyCount = 0;
					// 레이스 시야에 적의 수를 파악
					for (Unit enemyUnit : MyBotModule.Broodwar.enemy().getUnits()) {
						int unitDistance = wraith.getDistance(enemyUnit);

						if(unitDistance < wraith.getType().sightRange()){
							enemyCount++;
						}
					}
					
					// 적이 2명 이상이고 레이스의 마나가 50이 넘는 경우 클로킹 사용
					if (enemyCount >= 2 && wraith.getEnergy() >=50 && wraith.isCloaked() == false) {
						wraith.useTech(TechType.Cloaking_Field);
					}
					// 적이 1명이거나 없고 마나가 15이하인 경우 클로킹 해제
					else if(enemyCount <2 && wraith.isCloaked() == true ||
							wraith.getEnergy() <=15 && wraith.isCloaked() == true){
						wraith.useTech(TechType.Cloaking_Field);
					}
				}
			}
		}
		// 공격 모드
		else {
			Chokepoint EnemySecondChokePoint = BWTA.getNearestChokepoint(InformationManager.Instance()
					.getSecondChokePoint(InformationManager.Instance().enemyPlayer).getPoint());
			BaseLocation EnemyBaseLocation = InformationManager.Instance()
					.getMainBaseLocation(InformationManager.Instance().enemyPlayer);

			if (InformationManager.Instance().enemyPlayer != null
					&& InformationManager.Instance().enemyRace != Race.Unknown && InformationManager.Instance()
							.getOccupiedBaseLocations(InformationManager.Instance().enemyPlayer).size() > 0) {

				if (EnemySecondChokePoint != null) {
					for (Unit wraith : MyBotModule.Broodwar.self().getUnits()) {
						// 건물은 제외
						if (wraith.getType().isBuilding()) {
							continue;
						}
						// 모든 일꾼은 제외
						if (wraith.getType().isWorker()) {
							continue;
						}

						if (wraith.getType() == UnitType.Terran_Wraith) {
							// 적군의 SecondChokePoint에 모인 레이스의 숫자를 카운트
							Chokepoint attackToSecondChokePoint = BWTA.getNearestChokepoint(wraith.getPosition());
							if (attackToSecondChokePoint.getCenter().getX() == EnemySecondChokePoint.getCenter().getX() && 
								attackToSecondChokePoint.getCenter().getY() == EnemySecondChokePoint.getCenter().getY()) {
								attackToEnemyMainBaseControl.add(wraith.getID());
							}
							// 적군의 SecondChokePoint에 10기 이상 도착할 경우 적군 본진 공격
							if (attackToEnemyMainBaseControl.size() >= 10) {
								commandUtil.attackMove(wraith, EnemyBaseLocation.getPosition());
							} else {
								commandUtil.attackMove(wraith, EnemySecondChokePoint.getCenter());
							}
							
							
							int enemyCount = 0;
							// 레이스 시야에 적의 수를 파악
							for (Unit enemyUnit : MyBotModule.Broodwar.enemy().getUnits()) {
								int unitDistance = wraith.getDistance(enemyUnit);

								if(unitDistance < wraith.getType().sightRange()){
									enemyCount++;
								}
							}
							
							// 적이 2명 이상이고 레이스의 마나가 50이 넘는 경우 클로킹 사용
							if (enemyCount >= 2 && wraith.getEnergy() >=50 && wraith.isCloaked() == false) {
								wraith.useTech(TechType.Cloaking_Field);
							}
							// 적이 1명이거나 없고 마나가 15이하인 경우 클로킹 해제
							else if(enemyCount <2 && wraith.isCloaked() == true ||
									wraith.getEnergy() <=15 && wraith.isCloaked() == true){
								wraith.useTech(TechType.Cloaking_Field);
							}
						}
					}
				}
				
				//레이스가 6기 이하인 경우 수비모드로 전환
				if (MyBotModule.Broodwar.self().completedUnitCount(UnitType.Terran_Wraith) <= 6) {
					isFullScaleAttackStarted = false;
				}
			}
		}
	}
```


* 빌드 및 실행을 해봅시다. 빌드오더가 순차적으로 실행되어, 입구를 막고 Wraith 유닛이 공격을 하는 것을 볼 수 있습니다.

* Terran 종족의 Wraith Terran 전략은 게임을 승리하기보다 유리한 상황을 만들기에 적합한 전략입니다. 해당 전략을 응용하여 자신만의 전략을 개발해보세요.

## [다음글 : 2017년 대회 상위봇](./RankerBots)

## [첫화면 : Wiki Home](./home)