## (테란 전략 봇 - 1) BasicBot 을 활용한 FlameTerranBot

* 2018 알고리즘 경진대회는 BasicBot 프로젝트를 수정하여 봇 프로그램을 개발하는 것입니다.

* 짧은 시간내에 효과적으로 봇 프로그램을 개발하기 위해서는, 먼저 개발 방향과 개발 범위를 잘 수립한 후, BasicBot 에 대해 최소한만 추가/수정하여 개발하는 것을 권장합니다.

* 예시로써, BasicBot을 수정해서 Terran_FlameTerranBot 을 개발해보겠습니다.


## 개발 환경 설정

1. Eclipse 를 실행시킵니다

1. Package Explorer 에서 flameTerranBot 프로젝트를 선택합니다

1. 메뉴 -> Run -> Run Configurations... -> 왼쪽 트리에서 Java Application 밑에 flameTerranBot 을 선택합니다

1. 오른쪽 Arguments 탭 -> Working Directory : Others 에 C:\StarCraft 를 입력합니다


## 개발 방향

1. 아군 종족 결정 : Terran

1. 게임 전략 : Terran의 기본적인 지상 유닛인 Marine, Firebat, Medic을 생산하고, 특정 기술을 업그레이드 한 후 일정 병력이 모이면 공격한다.

## 개발 범위

1. 봇 이름 변경

1. 빌드 오더 입력

1. 공격 시작 조건 변경

## 1. 봇 이름 변경

* 프로젝트 이름을 Terran_FlameTerranBot 으로 변경합니다.

## 2. 빌드 오더 입력

* StrategyManager 의 setInitialBuildOrder() 에서 다음의 빌드 오더를 빌드 큐에 초기값으로 입력하도록 수정하였습니다.

```java
(StrategyManager.java)

public void setInitialBuildOrder() {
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
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // SCV 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Barrack 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Barracks,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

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
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // SCV 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Marine 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Engineering Bay 건설
        BuildManager.Instance().buildQueue
                .queueAsLowestPriority(InformationManager.Instance().getRefineryBuildingType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Engineering_Bay);

        // SCV 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Marine 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // SCV 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Marine 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // 지상유닛 방어력 업그레이드
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UpgradeType.Terran_Infantry_Armor, false);

        // Comsat Station 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Comsat_Station, false);

        // Academy 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Academy);

        // SCV 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Marine 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Barrack 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Barracks,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // SCV 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Marine 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // SCV 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Supply 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(
                InformationManager.Instance().getBasicSupplyProviderUnitType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Marine & Medic 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Medic,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Medic,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Barrack 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Barracks,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Medic 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Medic,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Stim Pack 업그레이드
        BuildManager.Instance().buildQueue.queueAsLowestPriority(TechType.Stim_Packs, false);

        // Marine & SCV 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Supply 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(
                InformationManager.Instance().getBasicSupplyProviderUnitType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Marine 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Supply 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(
                InformationManager.Instance().getBasicSupplyProviderUnitType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Marine 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Marine 사거리 업그레이드
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UpgradeType.U_238_Shells, false);

        // Barrack 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Barracks,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Supply 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(
                InformationManager.Instance().getBasicSupplyProviderUnitType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Firebat & Marine 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Firebat,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Firebat,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Supply 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(
                InformationManager.Instance().getBasicSupplyProviderUnitType(),
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);

        // Marine 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Terran_Marine,
                BuildOrderItem.SeedPositionStrategy.MainBaseLocation, true);
}
```

## 3. 공격 시작 조건 변경

* Marine, Firebat, Medic 유닛 갯수가 25개가 넘어가면 공격을 개시합니다.

```java
(StrategyManager.java)

public void executeCombat() {
	// 공격 모드가 아닐 때에는 전투유닛들을 아군 진영 길목에 집결시켜서 방어
        if (isFullScaleAttackStarted == false) {
            Chokepoint firstChokePoint = BWTA.getNearestChokepoint(InformationManager.Instance()
                    .getMainBaseLocation(InformationManager.Instance().selfPlayer).getTilePosition());
            Chokepoint SecondChokePoint = BWTA.getNearestChokepoint(InformationManager.Instance()
                    .getSecondChokePoint(InformationManager.Instance().selfPlayer).getPoint());

            // 마린,파이어뱃,메딕의 숫자를 합하여 12명 이하일 경우 본진 언덕에 집결
            if (FlameTerranUnitTypeCount() <= 12) {
                for (Unit unit : MyBotModule.Broodwar.self().getUnits()) {
                    if (FlameUnitType(unit) && unit.isIdle()) {
                        commandUtil.attackMove(unit, firstChokePoint.getCenter());
                    }
                }
            }

            // 마린,파이어뱃,메딕의 숫자를 합하여 12명 이상 25명 이하일 경우 앞마당 골목에 집결
            if (FlameTerranUnitTypeCount() > 12 && FlameTerranUnitTypeCount() <= 25) {
                for (Unit unit : MyBotModule.Broodwar.self().getUnits()) {
                    if (FlameUnitType(unit) && unit.isIdle()) {
                        commandUtil.attackMove(unit, SecondChokePoint.getCenter());
                    }
                }
            }

            // 마린,파이어뱃,메딕의 숫자를 합하여 26명 이상일 경우 공격모드로 전환
            if (FlameTerranUnitTypeCount() > 25) {
                if (InformationManager.Instance().enemyPlayer != null
                        && InformationManager.Instance().enemyRace != Race.Unknown && InformationManager.Instance()
                        .getOccupiedBaseLocations(InformationManager.Instance().enemyPlayer).size() > 0) {
                    isFullScaleAttackStarted = true;
                }
            }

            // 수비모드에서 적이 쳐들어온 경우
            for (Unit selfUnit : MyBotModule.Broodwar.self().getUnits()) {
                // 건물은 제외
                if (selfUnit.getType().isBuilding()) {
                    continue;
                }
                // 모든 일꾼은 제외
                if (selfUnit.getType().isWorker()) {
                    continue;
                }
                int enemyCount = 0;
                // 시야의 적군이 2마리 이상이고 체력이 35 이상일 때 스팀팩 사용
                for (Unit enemyUnit : MyBotModule.Broodwar.enemy().getUnits()) {
                    int unitDistance = selfUnit.getDistance(enemyUnit);

                    if (unitDistance < selfUnit.getType().sightRange()) {
                        enemyCount++;
                    }

                    if (enemyCount >= 2 && selfUnit.getHitPoints() >= 35) {
                        selfUnit.useTech(TechType.Stim_Packs);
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
                    for (Unit selfUnit : MyBotModule.Broodwar.self().getUnits()) {
                        // 건물은 제외
                        if (selfUnit.getType().isBuilding()) {
                            continue;
                        }
                        // 모든 일꾼은 제외
                        if (selfUnit.getType().isWorker()) {
                            continue;
                        }

                        int enemyCount = 0;
                        if (selfUnit.canAttack()) {
                            // 적군의 SecondChokePoint에 모인 아군 병력의 숫자를 카운트
                            Chokepoint attackToSecondChokePoint = BWTA.getNearestChokepoint(selfUnit.getPosition());
                            if (attackToSecondChokePoint.getCenter().getX() == EnemySecondChokePoint.getCenter().getX() &&
                                    attackToSecondChokePoint.getCenter().getY() == EnemySecondChokePoint.getCenter().getY()) {
                                attackToEnemyMainBaseControl.add(selfUnit.getID());
                            }
                            // 적군의 SecondChokePoint에 15명이상 도착할 경우 적군 본진 공격
                            if (attackToEnemyMainBaseControl.size() >= 15) {
                                commandUtil.attackMove(selfUnit, EnemyBaseLocation.getPosition());
                            } else {
                                commandUtil.attackMove(selfUnit, EnemySecondChokePoint.getCenter());
                            }

                            for (Unit enemyUnit : MyBotModule.Broodwar.enemy().getUnits()) {
                                int unitDistance = selfUnit.getDistance(enemyUnit);
                                // 시야에 들어온 적군의 수를 카운트
                                if (unitDistance < selfUnit.getType().sightRange()) {
                                    enemyCount++;
                                }
                                // 시야의 적군이 2마리 이상이고 체력이 35 이상일 때 스팀팩 사용
                                if (enemyCount >= 2 && selfUnit.getHitPoints() >= 35) {
                                    selfUnit.useTech(TechType.Stim_Packs);
                                }

                                // 러커가 버로우 할때 스캔 사용
                                if (enemyUnit.getType() == UnitType.Zerg_Lurker) {
                                    if (enemyUnit.isBurrowed()) {
                                        for (Unit findScanner : MyBotModule.Broodwar.self().getUnits()) {
                                            if (findScanner.getType() == UnitType.Terran_Comsat_Station) {
                                                if (unitDistance <= selfUnit.getType().groundWeapon().maxRange()) {
                                                    if (MyBotModule.Broodwar.getFrameCount() % 60 != 0) {
                                                        continue;
                                                    }
                                                    findScanner.useTech(TechType.Scanner_Sweep, enemyUnit.getPosition());
                                                }
                                            }
                                        }
                                    }
                                }
                            }
                        }
                    }
                }
                // 마린,파이어뱃,메딕의 숫자를 합하여 10명이하일 때 수비모드로 전환
                if (FlameTerranUnitTypeCount() <= 12) {
                    isFullScaleAttackStarted = false;
                }
            }
        }
}
```


* 빌드 및 실행을 해봅시다. 빌드오더가 순차적으로 실행되어, Flame 유닛이 공격을 하는 것을 볼 수 있습니다.

* Terran 종족의 Flame Terran 전략은 적군 종족이 Zerg 일때 승리할 확률이 높습니다. 하지만 초반 방어 로직이 없으므로 추가 보완을 통해 자신만의 전략을 개발해보시기 바랍니다.

## [다음글 : 2017년 대회 상위봇](./RankerBots)

## [첫화면 : Wiki Home](./home)