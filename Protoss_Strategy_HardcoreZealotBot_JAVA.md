## (프로토스 전략 봇 - 2) BasicBot 을 활용한 HardcoreZealotBot

* 2018 알고리즘 경진대회는 BasicBot 프로젝트를 수정하여 봇 프로그램을 개발하는 것입니다.

* 짧은 시간 내에 효과적으로 봇 프로그램을 개발하기 위해서는, 먼저 개발 방향과 개발 범위를 잘 수립한 후, BasicBot 에 대해 최소한만 추가/수정하여 개발하는 것을 권장합니다.

* 예시로써, BasicBot을 수정해서 Protoss_HardcoreZealotBot 을 개발해보겠습니다.


## 개발 환경 설정

1. Eclipse 를 실행시킵니다

1. Package Explorer 에서 hardcoreZealotBot 프로젝트를 선택합니다

1. 메뉴 -> Run -> Run Configurations... -> 왼쪽 트리에서 Java Application 밑에 hardcoreZealotBot 을 선택합니다

1. 오른쪽 Arguments 탭 -> Working Directory : Others 에 C:\StarCraft 를 입력합니다


## 개발 방향

1. 아군 종족 결정 : Protoss

1. 게임 전략 : Gateway 2개를 먼저 짓고, Zealot 유닛이 3마리 이상이 되었을 때 적의 위치로 공격하는 초반 러쉬 전략

## 개발 범위

1. 봇 이름 변경

1. 빌드 오더 입력

1. 공격 시작 조건 변경

## 1. 봇 이름 변경

* 프로젝트 이름을 Protoss_HardcoreZealotBot 으로 변경합니다.

## 2. 빌드 오더 입력

* StrategyManager 의 setInitialBuildOrder() 에서 다음의 빌드 오더를 빌드 큐에 초기값으로 입력하도록 수정하였습니다.

```java
(StrategyManager.java)

public void setInitialBuildOrder() {
	if (MyBotModule.Broodwar.self().getRace() == Race.Protoss) {


		BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());

            // SupplyUsed가 8 일때 파일런 빌드
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getBasicSupplyProviderUnitType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Gateway);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Gateway);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);

            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getBasicSupplyProviderUnitType(), BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);

            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getBasicSupplyProviderUnitType(), BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);

            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getBasicSupplyProviderUnitType(), BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);

            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getBasicSupplyProviderUnitType(), BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Gateway,BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);

         BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getBasicSupplyProviderUnitType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);
            BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Protoss_Zealot);

	}
}
```

## 3. 공격 시작 조건 변경

* Zealot 유닛 3개가 생산 완료되면 공격 모드로 전환하도록 수정하였습니다.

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

		// Protoss_Zealot 유닛이 3개 이상 생산되었고, 적군 위치가 파악되었으면 총공격 모드로 전환
		if (MyBotModule.Broodwar.self().completedUnitCount(UnitType.Protoss_Zealot) >= 3) {
                if (InformationManager.Instance().enemyPlayer != null
                        && InformationManager.Instance().enemyRace != Race.Unknown
                        && InformationManager.Instance().getOccupiedBaseLocations(InformationManager.Instance().enemyPlayer).size() > 0) {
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


* 빌드 및 실행을 해봅시다. 빌드오더가 순차적으로 실행되어, Zealot이 초반에 공격을 하는 것을 볼 수 있습니다.

* Protoss 종족의 Hardcore Zealot 전략은 저그 종족의 초반 유닛이 생성이 되지 않을 때, 승리 확률이 높습니다.

## [다음글 : 2017년 대회 상위봇](./RankerBots)

## [첫화면 : Wiki Home](./home)