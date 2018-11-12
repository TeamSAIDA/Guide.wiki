## (저그 전략 봇 - 2) BasicBot 을 활용한 FastMutaliskBot

* 2018 알고리즘 경진대회는 BasicBot 프로젝트를 수정하여 봇 프로그램을 개발하는 것입니다.

* 짧은 시간내에 효과적으로 봇 프로그램을 개발하기 위해서는, 먼저 개발 방향과 개발 범위를 잘 수립한 후, BasicBot 에 대해 최소한만 추가/수정하여 개발하는 것을 권장합니다.

* 예시로써, BasicBot을 수정해서 Zerg_FastMutaliskBot 을 개발해보겠습니다.


## 개발 환경 설정

1. Eclipse 를 실행시킵니다

1. Package Explorer 에서 TutorialLevel5Bot 프로젝트를 선택합니다

1. 메뉴 -> Run -> Run Configurations... -> 왼쪽 트리에서 Java Application 밑에 TutorialLevel5Bot 을 선택합니다

1. 오른쪽 Arguments 탭 -> Working Directory : Others 에 C:\StarCraft 를 입력합니다


## 개발 방향

1. 아군 종족 결정 : Zerg

1. 게임 전략 : 초반에는 Zerg 종족의 기본 지상 유닛인 Zergling 으로 최소한의 방어를 하고, 빠르게 Tech Tree 를 높여 공중 유닛 Mutalisk 4마리 생산한 후 Mutalisk 유닛을 선두로 하여 총공격을 가한다.

## 개발 범위

1. 봇 이름 변경

1. 빌드 오더 입력

1. 공격 시작 조건 변경

## 1. 봇 이름 변경

* 프로젝트 이름을 Zerg_FastMutaliskBot 으로 변경합니다.

## 2. 빌드 오더 입력

* StrategyManager 의 setInitialBuildOrder() 에서 다음의 빌드 오더를 빌드 큐에 초기값으로 입력하도록 수정하였습니다.

```java
(StrategyManager.java)

public void setInitialBuildOrder() {
	BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());

        // 9 dron spawningpoll
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Spawning_Pool, BuildOrderItem.SeedPositionStrategy.MainBaseLocation);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());

        // build gas
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Extractor);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());

        // overload
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Overlord);

        // zergling 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Zergling);

        // Lair 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Lair);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());

        // Spire 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Spire, BuildOrderItem.SeedPositionStrategy.MainBaseLocation);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());

        // 앞마당에 Hatchery 건설
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Hatchery, BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());

        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Overlord, BuildOrderItem.SeedPositionStrategy.MainBaseBackYard);

        // Mutailisk 생산
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Overlord, BuildOrderItem.SeedPositionStrategy.MainBaseBackYard);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Extractor, BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(), BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(), BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType(), BuildOrderItem.SeedPositionStrategy.FirstExpansionLocation);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);
        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Mutalisk, BuildOrderItem.SeedPositionStrategy.SeedPositionSpecified);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(UnitType.Zerg_Overlord, BuildOrderItem.SeedPositionStrategy.MainBaseBackYard);

        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
        BuildManager.Instance().buildQueue.queueAsLowestPriority(InformationManager.Instance().getWorkerType());
}
```

## 3. 공격 시작 조건 변경

* Mutalisk 4마리가 되면 적의 본진으로 이동을 하여 적의 유닛을 공격한다.
* 적 앞마당에 있던 Zergling 역시 총 공격모드가 되면 적의 본진으로 공격을 시작한다.
```java
(StrategyManager.java)

private void controlMutalisk() {
    if (MyBotModule.Broodwar.self().completedUnitCount(UnitType.Zerg_Mutalisk) < 3) {
        return;
    }
    BaseLocation enemyBaseLocation = InformationManager.Instance().getMainBaseLocation(InformationManager.Instance().enemyPlayer);
    // 처음 공격 개시
    if (!isAttackingEnemy) {
        isAttackingEnemy = true;
        // 적의 본진으로 이동
        MyBotModule.Broodwar.self().getUnits().stream()
                .filter(f1 -> f1.getType().equals(UnitType.Zerg_Mutalisk))
                .forEach(unit -> commandUtil.move(unit, enemyBaseLocation.getPosition()));
    } else {
        // 공격 모드 시, 적의 본진에 뮤탈이 다 죽었을 경우 attackmove로 이동
        if (enemyBaseLocation.getMinerals().isEmpty()) {
            MyBotModule.Broodwar.self().getUnits().stream()
                    .filter(f1 -> f1.getType().equals(UnitType.Zerg_Mutalisk))
                    .forEach(unit -> commandUtil.attackMove(unit, enemyBaseLocation.getPosition()));
        } else if (findAttackTarget() == null) {// 공격 모드 시, 적의 유닛이 없을 경우
            MyBotModule.Broodwar.self().getUnits().stream()
                    .filter(f1 -> f1.getType().equals(UnitType.Zerg_Mutalisk))
                    .forEach(unit -> commandUtil.attackMove(unit, enemyBaseLocation.getPosition()));
        } else {// 적의 유닛이 있을 경우 유닛을 공격
            MyBotModule.Broodwar.self().getUnits().stream()
                    .filter(f1 -> f1.getType().equals(UnitType.Zerg_Mutalisk))
                    .forEach(unit -> commandUtil.attackUnit(unit, findAttackTarget()));
        }
    }
}

// 적의 attack할 수 있는 unit을 찾는 메소드
private Unit findAttackTarget() {
    Unit target = null;
    for (Unit unit : MyBotModule.Broodwar.enemy().getUnits()) {
        if (unit.canAttack()) {
            target = unit;
            break;
        }
    }
    return target;
}

private void controlZergling() {
    // 공격모드일 경우 적 본진으로 공격 시작
    if (isAttackingEnemy) {
            BaseLocation enemyBaseLocation = InformationManager.Instance().getMainBaseLocation(InformationManager.Instance().enemyPlayer);
        MyBotModule.Broodwar.self().getUnits().stream()
                .filter(f1 -> f1.getType().equals(UnitType.Zerg_Zergling))
                .forEach(unit -> commandUtil.attackMove(unit, enemyBaseLocation.getPoint()));
    } else {
            Chokepoint enemySecondChokePoint = InformationManager.Instance().getSecondChokePoint(MyBotModule.Broodwar.enemy());
        // Zergling 6마리 이상이고, 적의 위치를 알면 적의 앞마당으로 이동하여 견제
        if (MyBotModule.Broodwar.self().completedUnitCount(UnitType.Zerg_Zergling) >= 6 && enemySecondChokePoint != null) {
            MyBotModule.Broodwar.self().getUnits().stream()
                    .filter(f1 -> f1.getType().equals(UnitType.Zerg_Zergling))
                    .forEach(unit -> commandUtil.attackMove(unit, enemySecondChokePoint.getPoint()));
        } else {// 처음 Zergling 생산 후 아군의 SecondChokePoint로 이동
            Chokepoint secondChokePoint = BWTA.getNearestChokepoint(InformationManager.Instance().getSecondChokePoint(InformationManager.Instance().selfPlayer).getCenter());
            MyBotModule.Broodwar.self().getUnits().stream()
                    .filter(f1 -> f1.getType().equals(UnitType.Zerg_Zergling))
                    .forEach(unit -> commandUtil.attackMove(unit, secondChokePoint.getCenter()));
        }
    }
}
```


* 빌드 및 실행을 해봅시다. 빌드오더가 순차적으로 실행되어, Mutalisk가 공격을 하는 것을 볼 수 있습니다.

* Zerg 종족의 Fast Mutal 전략은 적군 종족이 Terran 이거나 Protoss 일때는 승리할 확률이 높지만, Zerg 종족을 상대로는 거의 승리하지 못하는 전략입니다. 적군 종족에 따라 다른 전략을 사용하는 등 자신만의 전략을 개발해보세요.

## [다음글 : 2017년 대회 상위봇](./RankerBots)

## [첫화면 : Wiki Home](./home)