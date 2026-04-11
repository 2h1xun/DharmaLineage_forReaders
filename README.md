# 『서역중화해동불조원류』 해동원류 법맥 네트워크 데이터 / Data on the Dharma Lineage Network

이 저장소는 『서역중화해동불조원류』 해동원류에 기록된 3,321명의 승려에 대한 노드와 엣지 데이터, 그리고 gephi로 출력한 네트워크 그래프 파일을 공유합니다.

This repository shares node and edge data for 3,321 monks recorded in the *Haedong-wonlyu*海東源流 section of the *Seoyeogjunghwa-haedongbuljowonlyu*西域中華海東佛祖源流(*The Origin of the Buddha Lineage in the Western Regions, China, and Korea*), along with network graph files exported via Gephi.

---

## 📁 파일 구성 / File Structure

| 파일명 / Filename                     | 설명 / Description                                                                                          |
|---------------------------------------|-------------------------------------------------------------------------------------------------------------|
| `서역중화해동불조원류-해동원류-Node.csv`     | 해동원류에 기록된 노드(승려)에 대한 CSV 형태의 데이터 테이블 / A CSV data table of nodes (monks) recorded in the *Haedong-wonlyu*.   |
| `서역중화해동불조원류-해동원류-Edge.csv`     | 노드 간 법맥 관계를 'hasDisciple'로 매개한 데이터 테이블 / A CSV data table connecting nodes through the relationship 'hasDisciple' to represent dharma lineages.    |
| `서역중화해동불조원류-해동원류.gephi`    | 노드와 엣지를 Gephi를 통해 출력한 네트워크 그래프 파일 / A network graph file of nodes and edges created and exported using Gephi.                                         |

## 🌐 데이터와 네트워크에 대하여 / About the Data and Network

### 데이터 활용 / Data Usage
- `서역중화해동불조원류-해동원류-Node.csv`와 `서역중화해동불조원류-해동원류-Edge.csv`는 인문학 및 불교학 관련 제반 연구에 자유롭게 활용·가공하실 수 있습니다.
- *The Node and Edge data files can be freely used and processed for various research purposes in the humanities and Buddhist studies.*

### 시각화 웹사이트 / Visualization Website
- `서역중화해동불조원류-해동원류.gephi`는 승려 검색 및 법사(法師)-법제(法弟) 관계 탐색이 가능한 웹사이트로 발행하였습니다.
- *A website is published  based on the Gephi file, where users can search for specific monks and explore Master-Disciple relationships.*
- 접속 주소 / Access URL: https://2hixun.github.io/DharmaLineage/

### 업데이트 계획 / Update Plan
- 본 데이터는 오탈자 수정 및 생몰년 부기 등을 위해 지속적으로 업데이트됩니다.
- *This data is continuously updated to correct typographical errors and add supplementary information, such as birth and death dates.*

## 📄 작업 과정에 대한 세부 내용 / Detailed Work Process
- 해당 네트워크 설계의 작업 과정(이본 검토, 데이터 편찬, 그래프 출력 등)에 대한 세부 내용은 [「조선 후기 법맥 네트워크 설계」](https://journal.kabs.re.kr/media/sites/ksbs/2026-086-00/N0060860012/N0060860012.pdf)를 참조하여 주시기 바랍니다.
- For detailed information on the network design process (including the review of variant editions, data compilation, and graph generation), please refer to ["Design of a Dharma Lineage Network for Late Joseon Monks"](https://journal.kabs.re.kr/media/sites/ksbs/2026-086-00/N0060860012/N0060860012.pdf).
