## (저그 전략 봇 - 1) BasicBot 을 활용한 6DronZerglingBot

* 2018 알고리즘 경진대회는 BasicBot 프로젝트를 수정하여 봇 프로그램을 개발하는 것입니다.

* 짧은 시간내에 효과적으로 봇 프로그램을 개발하기 위해서는, 먼저 개발 방향과 개발 범위를 잘 수립한 후, BasicBot 에 대해 최소한만 추가/수정하여 개발하는 것을 권장합니다.

* 예시로써, BasicBot을 수정해서 6DronZerglingBot 을 개발해보겠습니다.


## 개발 환경 설정

1. Eclipse 를 실행시킵니다

1. Package Explorer 에서 6DronZerglingBot 프로젝트를 선택합니다

1. 메뉴 -> Run -> Run Configurations... -> 왼쪽 트리에서 Java Application 밑에 6DronZerglingBot 을 선택합니다

1. 오른쪽 Arguments 탭 -> Working Directory : Others 에 C:\StarCraft 를 입력합니다


## 개발 방향

1. 아군 종족 결정 : Zerg

1. 게임 전략 : 초반에 6마리까지 Dron을 생성한 후, 빠르게 Spawningpool을 지어 빠르게 Zergling을 생성하여 상대방편의 공격 유닛이 생성하기 전에 빠르게 초반 공격을 가는 전략

## 개발 범위

1. 봇 이름 변경

1. 빌드 오더 입력

1. 공격 시작 조건 변경

## 1. 봇 이름 변경

* 프로젝트 이름을 Zerg_6DronZerglingBot 으로 변경합니다.

## 2. 빌드 오더 입력

* StrategyManager 의 setInitialBuildOrder() 에서 다음의 빌드 오더를 빌드 큐에 초기값으로 입력하도록 수정하였습니다.

```java
(StrategyManager.java)

        public void setInitialBuildOrder() {
		if (MyBotModule.Broodwar.self().getRace() == Race.Zerg) {
			BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
			BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());

			// SupplyUsed가 6 일때 스포닝풀
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Spawning_Pool, BuildOrderItem.SeedPositionStrategy.MainBaseLocation);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());

			// 6 저글링 생산 
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Overlord);
			
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
			BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
			BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
			BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getRefineryBuildingType());
			
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Hatchery, BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UpgradeType.Metabolic_Boost);
			
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
			BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
		}
	}
```

## 3. 공격 시작 조건 변경

* Zergling 유닛 6마리가 생산 완료되면 공격 모드로 전환하도록 수정하였습니다.

```java
(StrategyManager.java)

public void executeCombat() {
	// 공격 모드가 아닐 때에는 전투유닛들을 아군 진영 길목에 집결시켜서 방어
	if (isFullScaleAttackStarted == false) {
		Chokepoint firstChokePoint = BWTA.getNearestChokepoint(InformationManager.Instance().getMainBaseLocation(InformationManager.Instance().selfPlayer).getTilePosition());

		for (Unit unit : MyBotModule.Broodwar.self().getUnits()) {
			if (unit.getType() == InformationManager.Instance().getBasicCombatUnitType() && unit.isIdle()) {
				commandUtil.attackMove(unit, firstChokePoint.getCenter());
			}
		}

		// Zerg_Zergling 유닛이 6개 이상 생상되었고, 적군 위치가 파악되었으면 총공격 모드로 전환
	        if (MyBotModule.Broodwar.self().completedUnitCount(UnitType.Zerg_Zergling) >= 6) {
			if(InformationManager.Instance().enemyPlayer != null 
			        && InformationManager.Instance().enemyRace != Race.Unknown
				   && InformationManager.Instance().getOccupiedBaseLocations(InformationManager.Instance().enemyPlayer).size() > 0){
					isFullScaleAttackStarted = true;
			}
		}
	}
	// 공격 모드가 되면, 모든 전투유닛들을 적군 Main BaseLocation 로 공격 가도록 합니다
	else {
		...
	}
	...
}
```


* 빌드 및 실행을 해봅시다. 빌드오더가 순차적으로 실행되어, Zergling이 공격을 하는 것을 볼 수 있습니다.

* Zerg 종족의 6Dron 전략은 초반 러쉬에 준비를 하지 못한 봇에게 유리합니다. 적군의 전략에 따라 다른 전략을 사용하는 등 자신만의 전략을 개발해보세요.

## [다음글 : 2017년 대회 상위봇](./RankerBots)

## [첫화면 : Wiki Home](./home)