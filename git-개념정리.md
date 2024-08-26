## Welcome to the git_practice wiki!

<div>
    커밋(commit) : 프로젝트 디렉토리의 특정 모습을 하나의 버전으로 남기는 행위&결과물 <br/>
    레포지토리(repository) : 커밋이 저장되는 곳 <br/>
</div>

<br/>
<div>
    레포지토리 만들기<br/>
    `$git init` <br/>
    `Initialized empty Git repository in [git root]/.git`
    <ul>
        <li>비어있는 레포지토리를 생성했다.</li>
        <li>하위에 .git디렉토리가 생성됨</li>
    <ul>
</div>

<br/>
<div>
    Git구조<br/>
    <ul>
        <li>Working directory: 작업영역. Working tree라고도 함 </li>
        <li>Staging area : commit대상 파일들을 올려두는 곳 </li>
        <li>Repository : 커밋할때의 모습을 버전으로 올려두는 곳 </li>
    <ul>
</div>

<br/>
<div>
    Git에서 관리되는 파일의 상태<br/>
    <ul>
        <li>Untracked : 한번도 올라간적 없는 파일 </li>
        <li>Tracked : 한번이라도 올라가서 추적이 되는 파일 
            <ul>
                <li>Staged : add되어서 stage area에 올라가있는 상태 </li>
                <li>Unmodified : commit한 버전과 다른점이 없는 상태 </li>
                <li>Modified : commit한 버전과 다른점이 있는 상태 </li>
            </ul>
        </li>
    </ul>
</div>

<br/>

<div>
    리모트 레포지토리의 장점 <br/>
    <ol>
        <li>안정성 : 로컬 환경에 문제가 생겼을때 작업물을 보호할 수 있다. </li>
        <li>협업성 : 다른 개발자들과 리모트 레포지토리에 개발을 같이 진행할 수 있다. </li>
    </ol>
</div>
