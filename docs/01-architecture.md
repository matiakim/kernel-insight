# 전체 아키텍처 한눈에 보기

> **이 장의 목적**: 리눅스 7.3.6의 mm 계층과 VFS·파일시스템 계층을 30개 기능 단위로 나누고, 단위들이 서로 어떻게 호출하고 디스패치하고 깨우는지 **한 장의 그림**과 그 근거 표로 정리한다. 이후의 모든 장은 이 그림의 상자 하나를 확대해서 설명한다.
>
> **근거**: 그림의 화살표 37개와 근거 103건은 생성 스크립트(scripts/make_arch_svg.py)가 호출 색인과 7.3.6 소스 원문에 대조해 검증했다. 이 장의 표는 모두 같은 데이터에서 scripts/sync_arch_md.py가 생성하므로 손으로 고친 숫자가 없다.
>
> **함께 볼 장**: [서문](00-introduction.md) · [기능 간 상호작용](90-interactions.md) · [부록 C. 상호참조 매트릭스](appendix-c-xref-matrix.md)

## 1. 전체 구조도

[![Linux 7.3.6 mm·fs 전체 아키텍처](diagrams/architecture-overview.svg)](diagrams/architecture-overview.svg)

*그림 1. Linux 7.3.6 mm·VFS 전체 아키텍처. 상자를 누르면 해당 장으로 이동한다(HTML판). 번호는 §4 표의 번호와 같다.*

그림은 세 개의 세로 영역과 위에서 아래로 내려가는 층으로 읽는다.

| 영역 | 의미 |
|---|---|
| 맨 위 회색 띠 | **사용자 공간**. 시스템 콜 화살표가 각 진입 단위(FS-06·FS-11·FS-10·FS-07·FS-15·MM-05)로 내려오고, "메모리 접근"은 페이지 폴트가 되어 MM-06으로 들어간다(⑧). |
| 왼쪽 파란 영역 | **VFS·파일시스템 계층**(제3부). 위에서부터 시스템 콜을 받는 단위, 이름 공간(FS-03·FS-04·FS-05·FS-02), 연산 테이블 경계(FS-01), 파일시스템 구현(FS-12·FS-14·FS-13), 블록 매핑(FS-08) 순서로 쌓인다. |
| 가운데 노란 영역 | **공유 계층**: 페이지 캐시(MM-08)와 더티 추적·라이트백(FS-09). 데이터는 mm이 관리하는 folio에 담기지만 채우고 비우는 일은 파일시스템이 한다. 두 계층이 가장 촘촘하게 맞물리는 곳이다. |
| 오른쪽 초록 영역 | **mm 계층**(제2부). 위 두 줄은 프로세스 주소 공간과 그 확장(MM-05·MM-06·MM-11, MM-15·MM-07·MM-13), 셋째 줄은 메모리 압박 대응(MM-10·MM-09·MM-14·MM-12), 아래 세 줄은 할당자 스택(MM-03·MM-04 → MM-02 → MM-01)이다. |
| 왼쪽 아래 회색 파선 영역 | **블록 계층**(범위 밖). FS-08과 MM-10이 bio를 넘기는 경계(`submit_bio()`)와 I/O 완료 콜백만 표시했다. |
| 맨 아래 회색 띠 | **하드웨어**: 저장 장치, CPU·MMU·TLB, DRAM·NUMA 노드. |

파선 테두리의 "기타 디스크·네트워크 FS" 상자는 xfs·btrfs·NFS처럼 이 책이 다루지 않는 파일시스템의 자리다. ext4와 같은 위치에서 FS-01의 연산 테이블을 구현하고 FS-08을 쓴다는 것만 보여 준다. FS-01에서 각 구현으로 내려가는 번호 없는 가는 회색 파선도 같은 연산 테이블 디스패치를 보조로 표시한 것이다.

화살표의 선 모양은 **결합 방식**을, 색은 **경로 그룹**을 나타낸다.

| 선 모양 | 결합 방식 | 예 |
|---|---|---|
| 실선 | 직접 함수 호출. 호출 쪽이 대상 함수를 이름으로 안다. | `filemap_read()` → `page_cache_sync_ra()` |
| 파선 | 연산 테이블(ops) 디스패치. 공통 코드가 함수 포인터로 부르고, 무엇이 실행될지는 객체가 결정한다. | `vfs_read()` → `->read_iter()` |
| 점선 | 비동기 깨우기. 요청한 쪽은 기다리지 않고 커널 스레드나 워크큐가 나중에 처리한다. | `wakeup_kswapd()` → kswapd |

| 색 | 그룹 | 대표 질문 |
|---|---|---|
| 파랑 A | 파일 데이터 경로 | read(2)·write(2)의 데이터는 어디를 거쳐 디스크에 닿는가 |
| 초록 B | 페이지 폴트 | 사용자 공간의 메모리 접근이 어떻게 물리 페이지와 연결되는가 |
| 주황 C | 메모리 압박 | 메모리가 부족할 때 누가 무엇을 비우는가 |
| 보라 D | 이름 공간·열기·exec | 경로 이름이 어떻게 inode와 file이 되고, exec는 mm과 어떻게 만나는가 |
| 회색 E | 커널 메모리 할당·부팅 | 커널 내부 할당자들은 어떻게 버디 위에 쌓이는가 |

그림은 모든 호출이 아니라 **각 단위의 역할을 대표하는 경로**만 담았다. 단위 사이의 실제 의존 관계 전체는 §7의 히트맵과 [부록 C](appendix-c-xref-matrix.md)에서 숫자로 확인할 수 있다.

## 2. 커널에 들어오는 두 개의 문

mm과 VFS는 커널에 들어오는 방식부터 다르다. 이 차이를 먼저 잡아 두면 그림의 위쪽 절반이 쉽게 읽힌다.

- **명시적 진입: 시스템 콜**. open(2), read(2), mount(2), execve(2)처럼 사용자가 커널에 무엇을 해 달라고 직접 요청한다. VFS의 거의 모든 경로가 여기서 시작한다. 그림 왼쪽 위의 FS-06(열기), FS-07(읽기·쓰기), FS-15(exec) 상자가 이 문에 해당한다. mm도 mmap(2)·munmap(2)·mprotect(2)·madvise(2) 같은 시스템 콜을 갖지만(MM-05), 이 호출들은 주소 공간의 "지도"만 바꿀 뿐 실제 메모리를 거의 할당하지 않는다.
- **암묵적 진입: 페이지 폴트**. 사용자 프로그램은 메모리를 읽고 쓸 뿐 커널을 부르지 않는다. 페이지 테이블에 매핑이 없거나 권한이 맞지 않을 때만 CPU가 예외를 일으키고, 그제서야 커널이 물리 페이지를 할당하거나 파일에서 읽어 온다(MM-06). 즉 mm의 실제 작업 대부분은 **요청 시점이 아니라 접근 시점**에 일어난다.

두 문은 페이지 캐시에서 만난다. read(2)로 읽든 mmap(2)으로 매핑한 뒤 접근하든 같은 파일의 같은 오프셋은 같은 folio를 본다. 그래서 그림에서 A 그룹(파일 데이터)과 B 그룹(폴트)의 화살표가 모두 가운데 노란 영역으로 모인다.

세 번째 진입 방식은 **커널 스스로 시작하는 작업**이다. kswapd, flusher, khugepaged, kcompactd 같은 커널 스레드와 워크큐는 사용자 요청 없이 백그라운드에서 메모리를 회수하고, 더티 데이터를 기록하고, 페이지를 합친다. 이 실행 주체들은 §6에 정리했다.

## 3. 30개 기능 단위

각 기능 단위는 소스 파일의 묶음이다. 모든 mm/·fs/ 파일과 관련 헤더를 정확히 하나의 단위에 배정했고(scripts/units.py), 단위 하나가 이 책의 장 하나가 된다. 아래 표의 "소유 파일"과 "줄 수"는 그 배정 결과를 색인에서 센 값이다. 핵심 자료구조는 각 장에서 가장 먼저 읽어야 할 구조체다.

<!-- BEGIN:units -->
| 장 | 기능 단위 | 역할 | 핵심 자료구조 | 소스 파일 | 줄 수 |
|---|---|---|---|---:|---:|
| [MM-01](mm-01-physical-memory.md) | 물리 메모리 모델과 초기화 | 물리 메모리를 노드·존·페이지 프레임으로 표현하고, 부팅 초기에 memblock이 관리하던 메모리를 버디 할당자로 넘긴다. | `struct pglist_data`, `struct zone`, `struct folio` | 28 | 23,381 |
| [MM-02](mm-02-page-allocator.md) | 버디 페이지 할당자 | 2^order개의 연속 페이지 프레임을 할당·해제한다. 워터마크·CPU별 페이지 목록(pcp)·migratetype을 관리하고, 부족하면 슬로우패스에서 컴팩션·직접 회수·OOM을 차례로 시도한다. | `struct free_area`, `struct per_cpu_pages` | 17 | 11,895 |
| [MM-03](mm-03-slab-allocator.md) | 슬랩 할당자(SLUB)와 kmalloc | 커널 객체 크기 단위 할당(kmalloc·kmem_cache)을 맡는다. 버디에서 받은 페이지를 객체 슬롯으로 나누고 CPU별 sheaf로 빠르게 공급한다. | `struct kmem_cache`, `struct slab` | 5 | 14,941 |
| [MM-04](mm-04-vmalloc-percpu.md) | vmalloc·percpu와 기타 커널 메모리 할당자 | 흩어진 페이지를 연속 가상 주소로 묶는 vmalloc, CPU별 변수 영역(percpu), 예약 풀(mempool), 실행 코드용 메모리(execmem)를 제공한다. | `struct vmap_area`, `struct pcpu_chunk` | 22 | 17,148 |
| [MM-05](mm-05-address-space-vma.md) | 프로세스 주소 공간과 VMA | 프로세스 주소 공간을 VMA 단위로 나누어 maple tree로 관리하고, mmap·munmap·mremap·mprotect로 VMA를 만들고 쪼개고 합친다. | `struct mm_struct`, `struct vm_area_struct` | 17 | 27,305 |
| [MM-06](mm-06-page-table-fault.md) | 페이지 테이블과 페이지 폴트 처리 | 다단계 페이지 테이블을 관리하고, 페이지 폴트 때 익명·파일·COW 폴트를 처리해 PTE를 채운다. GUP, 매핑 해제와 TLB 무효화도 맡는다. | `struct vm_fault`, `struct mmu_gather` | 17 | 22,548 |
| [MM-07](mm-07-rmap.md) | 역매핑(rmap) | 물리 folio에서 그것을 매핑한 모든 VMA·PTE를 거꾸로 찾는 역매핑을 유지한다. 회수·마이그레이션이 매핑을 끊을 때 쓴다. | `struct anon_vma`, `struct anon_vma_chain` | 4 | 4,735 |
| [MM-08](mm-08-page-cache.md) | 페이지 캐시와 readahead | 파일 데이터를 folio 단위로 캐시하고(XArray), 버퍼드 읽기·쓰기, 미리 읽기, mmap 폴트가 공유하는 경로를 제공한다. | `struct address_space`, `struct file_ra_state` | 8 | 12,954 |
| [MM-09](mm-09-reclaim.md) | 페이지 회수(reclaim)와 LRU | LRU(클래식·MGLRU)에서 덜 쓰인 folio를 골라 회수하고, kswapd·직접 회수·shrinker로 메모리 압박에 대응한다. | `struct lruvec`, `struct scan_control`, `struct shrinker` | 9 | 13,086 |
| [MM-10](mm-10-swap.md) | 스왑과 압축 스왑(zswap) | 익명 메모리를 스왑 장치로 내보내고 다시 읽어 온다. 슬롯 할당(클러스터), 스왑 캐시, 압축 캐시 zswap과 zsmalloc을 포함한다. | `struct swap_info_struct`, `struct swap_cluster_info` | 12 | 12,115 |
| [MM-11](mm-11-hugepages.md) | 대형 페이지: THP와 HugeTLB | PMD·PUD 크기 대형 페이지를 투명하게(THP·mTHP) 또는 명시적으로(HugeTLB·hugetlbfs) 제공해 TLB 효율을 높인다. | `struct hstate` | 15 | 22,286 |
| [MM-12](mm-12-compaction-migration.md) | 컴팩션·마이그레이션·핫플러그·메모리 오류 처리 | folio를 옮겨 연속 공간을 만들고(컴팩션) 물리 위치를 바꾸며(마이그레이션), 메모리 핫플러그와 하드웨어 메모리 오류를 처리한다. | `struct compact_control` | 13 | 15,760 |
| [MM-13](mm-13-numa-tiering.md) | NUMA 메모리 정책·메모리 티어링·DAMON | NUMA 노드 간 배치 정책(mempolicy)과 자동 NUMA 밸런싱, 메모리 티어 간 승격·강등, DAMON 접근 모니터링을 담당한다. | `struct mempolicy`, `struct memory_tier`, `struct damon_ctx` | 23 | 22,430 |
| [MM-14](mm-14-memcg-oom.md) | 메모리 cgroup과 OOM 킬러 | cgroup별 메모리 사용량을 계정·제한·보호하고(memcg), 회수로도 확보하지 못하면 OOM 킬러가 종료할 프로세스를 고른다. | `struct mem_cgroup`, `struct page_counter`, `struct oom_control` | 12 | 14,429 |
| [MM-15](mm-15-shmem-misc.md) | shmem/tmpfs·KSM·userfaultfd 등 부가 기능과 디버깅 도구 | shmem/tmpfs·memfd·secretmem, KSM, madvise·mlock, userfaultfd 같은 부가 기능과 KASAN·KFENCE 등 디버깅 도구를 모은다. | `struct shmem_inode_info`, `struct userfaultfd_ctx` | 54 | 46,813 |
| [FS-01](fs-01-vfs-object-model.md) | VFS 객체 모델과 연산 테이블 | VFS 핵심 객체(super_block·inode·dentry·file)와 파일시스템이 구현하는 연산 테이블을 정의한다. 파일시스템 호출은 모두 이 경계에서 디스패치된다. | `struct super_block`, `struct inode`, `struct dentry`, `struct file` | 10 | 7,518 |
| [FS-02](fs-02-mount.md) | 파일시스템 등록과 마운트 | 파일시스템 유형 등록, fs_context 기반 마운트, 슈퍼블록 수명, 마운트 트리·마운트 네임스페이스·전파를 관리한다. | `struct file_system_type`, `struct fs_context`, `struct mount` | 23 | 16,034 |
| [FS-03](fs-03-path-lookup.md) | 경로 탐색(path lookup) | 경로 문자열을 성분별로 따라가며 dentry와 마운트를 찾는다(RCU-walk 우선, 실패 시 REF-walk). 열기·생성·삭제·이름 변경도 여기서 이루어진다. | `struct nameidata`, `struct path` | 7 | 8,110 |
| [FS-04](fs-04-dcache.md) | 디렉터리 엔트리 캐시(dcache) | 이름 → inode 대응을 캐시하는 dentry 해시와 LRU를 관리하고, 병렬 조회와 dentry 수명을 다룬다. | `struct dentry`, `struct qstr` | 2 | 4,197 |
| [FS-05](fs-05-inode.md) | inode 캐시와 파일 속성(attr·stat·xattr·ACL) | inode 캐시와 수명(iget·evict), 권한 검사, 속성 변경·조회(setattr·statx), 확장 속성(xattr)과 POSIX ACL을 다룬다. | `struct inode`, `struct kstat`, `struct xattr_handler` | 13 | 10,037 |
| [FS-06](fs-06-file-fd.md) | 파일 객체와 파일 디스크립터 | 열린 파일 객체와 프로세스별 파일 디스크립터 테이블을 관리한다. open·close·dup·fcntl·ioctl의 공통 경로다. | `struct file`, `struct files_struct`, `struct fdtable` | 11 | 7,938 |
| [FS-07](fs-07-file-io-path.md) | 파일 I/O 경로: read/write·Direct I/O·splice | read·write 계열 시스템 콜을 kiocb·iov_iter로 표준화해 파일시스템에 넘기고, 다이렉트 I/O·splice·copy_file_range를 처리한다. | `struct kiocb`, `struct iov_iter` | 7 | 8,250 |
| [FS-08](fs-08-block-mapping.md) | 블록 매핑 계층: buffer_head·mpage·iomap·DAX | 파일 오프셋을 디스크 블록에 매핑하고 bio를 만들어 블록 계층에 제출한다(buffer_head·mpage·iomap). DAX는 페이지 캐시를 건너뛴다. | `struct buffer_head`, `struct iomap`, `struct bio` | 21 | 17,160 |
| [FS-09](fs-09-writeback.md) | 더티 페이지 추적·라이트백·동기화 | 더티 folio·inode를 추적하고 쓰기 속도를 조절하며(balance_dirty_pages), flusher 워크가 라이트백을 수행한다. sync 계열 시스템 콜도 포함한다. | `struct bdi_writeback`, `struct writeback_control` | 8 | 8,998 |
| [FS-10](fs-10-locks-notify.md) | 파일 잠금과 변경 알림(fsnotify) | POSIX·flock·OFD 파일 잠금과 lease, fsnotify 기반 변경 알림(inotify·fanotify)을 제공한다. | `struct file_lock`, `struct fsnotify_group` | 18 | 13,323 |
| [FS-11](fs-11-event-files.md) | 파이프·이벤트 파일과 I/O 다중화(poll·epoll·aio) | pipe, eventfd·signalfd·timerfd 같은 이벤트 파일, poll·select·epoll 다중화와 aio를 구현한다. | `struct pipe_inode_info`, `struct eventpoll` | 10 | 10,642 |
| [FS-12](fs-12-pseudo-fs.md) | 의사 파일시스템: procfs·sysfs/kernfs·pidfs 등 | 디스크 없이 커널 상태를 파일로 보여 주는 procfs·sysfs(kernfs)·debugfs·pidfs 등과 seq_file 인터페이스를 다룬다. | `struct seq_file`, `struct kernfs_node`, `struct proc_dir_entry` | 87 | 45,516 |
| [FS-13](fs-13-ext4-jbd2.md) | 디스크 파일시스템 사례 연구: ext4와 jbd2 | 대표 디스크 파일시스템 ext4(extent·mballoc·지연 할당)와 저널링 계층 jbd2를 사례로, 위 계층들이 실제로 어떻게 쓰이는지 보여 준다. | `struct ext4_sb_info`, `struct ext4_inode_info`, `struct transaction_s` | 58 | 81,023 |
| [FS-14](fs-14-stacking-network-security.md) | 스택형·네트워크·보안 파일시스템 기능 | 다른 파일시스템 위에 쌓는 overlayfs·FUSE, 네트워크 파일시스템 공통 계층 netfs·fscache, 암호화(fscrypt)·무결성(fs-verity)·quota를 다룬다. | `struct ovl_fs`, `struct fuse_conn`, `struct netfs_io_request` | 120 | 70,106 |
| [FS-15](fs-15-exec-binfmt.md) | 프로그램 실행(exec)과 바이너리 포맷 | execve(2)로 실행 파일을 읽어 새 주소 공간을 구성하고(binfmt: ELF·script·misc), 코어 덤프를 만든다. | `struct linux_binprm`, `struct linux_binfmt` | 11 | 11,502 |
| | **합계** | | | **662** | **602,180** |
<!-- END:units -->

이 단위들을 층으로 묶으면 다음과 같다.

**VFS 위쪽: 시스템 콜을 받는 단위**. FS-06(파일 객체·fd 테이블·open/close·fcntl/ioctl), FS-11(파이프·이벤트 파일·poll/epoll/aio), FS-10(파일 잠금과 fsnotify), FS-07(read/write·Direct I/O·splice), FS-15(exec와 바이너리 포맷)는 사용자 요청을 받아 아래 단위들의 기능을 조합한다. 이들은 파일 데이터 자체를 들고 있지 않다.

**VFS 가운데: 이름 공간과 객체**. FS-03(경로 탐색)이 이름을 FS-04(dcache)의 dentry로, dentry를 FS-05(inode 캐시와 속성)의 inode로 바꾸고, FS-02(등록·마운트·슈퍼블록)가 여러 파일시스템을 하나의 트리로 엮는다. 이 네 단위의 객체(`struct dentry`, `struct inode`, `struct mount`, `struct super_block`)가 VFS의 뼈대다.

**VFS 아래쪽: 연산 테이블 경계와 구현**. FS-01(VFS 객체 모델)이 정의한 연산 테이블을 경계로 그 위는 파일시스템을 모르는 공통 코드, 그 아래는 FS-13(ext4·jbd2), FS-12(procfs·sysfs/kernfs·pidfs 같은 의사 파일시스템), FS-14(overlayfs·FUSE·netfs·fscrypt 같은 스택형·네트워크·보안 기능) 같은 구현이다. 디스크 파일시스템은 FS-08(블록 매핑: buffer_head·mpage·iomap·DAX)을 써서 파일 오프셋을 디스크 블록으로 바꾸고 bio를 만들어 블록 계층에 넘긴다.

**공유 계층**. MM-08(페이지 캐시와 readahead)과 FS-09(더티 추적·라이트백·동기화)는 하는 일이 하나다. 파일 데이터를 메모리에 두고, 더티가 된 것을 적당한 속도로 디스크에 돌려준다. 소스도 두 디렉터리에 걸쳐 있어서, FS-09는 fs/fs-writeback.c와 함께 mm/page-writeback.c·mm/backing-dev.c를 포함한다.

**mm 위쪽: 프로세스 주소 공간**. MM-05(VMA와 mmap)가 주소 공간의 지도를 관리하고, MM-06(페이지 테이블과 폴트)이 실제 매핑을 만든다. MM-07(역매핑)은 반대 방향, 즉 "이 folio를 매핑한 PTE는 어디인가"에 답한다. MM-11(THP·HugeTLB)은 큰 페이지로, MM-15(shmem/tmpfs·KSM·userfaultfd·madvise·mlock 등)는 특수 목적으로 이 구조를 확장한다.

**mm 가운데: 메모리 압박 대응**. MM-09(회수와 LRU)가 중심이고, MM-10(스왑과 zswap)이 익명 메모리를 내보낼 곳을, MM-14(memcg와 OOM 킬러)가 cgroup별 한도와 회수 범위, 최후의 수단을, MM-12(컴팩션·마이그레이션·핫플러그·메모리 오류)가 단편화 해소와 페이지 이동을, MM-13(NUMA 정책·메모리 티어·DAMON)이 페이지 배치를 담당한다.

**mm 아래쪽: 할당자 스택**. MM-01(물리 메모리 모델: 노드·존·`struct page`·folio)을 바탕으로 MM-02(버디 할당자)가 페이지 단위 할당을 하고, MM-03(SLUB·kmalloc)과 MM-04(vmalloc·percpu 등)가 그 위에서 작은 객체와 가상 연속 영역을 만든다. 커널의 모든 메모리 할당은 결국 버디로 모인다.

## 4. 다섯 가지 대표 경로

여기서는 그림의 화살표를 그룹별로 따라가며 설명하고, 각 화살표의 근거를 표로 붙인다. 근거 표의 "결합" 열은 선 모양(직접 호출·ops 디스패치·비동기)이고, "근거" 열의 위치는 모두 7.3.6 소스의 실제 줄이다.

### 4.1 A. 파일 데이터 경로 (①~⑦)

read(2)는 FS-07의 `vfs_read()`가 `new_sync_read()`를 거쳐 `->read_iter()`로 디스패치하면서 파일시스템에 들어간다(①). ext4의 `ext4_file_read_iter()`는 버퍼드 읽기라면 `generic_file_read_iter()`를 거쳐 페이지 캐시의 `filemap_read()`를 부른다(②). 캐시에 없는 범위는 미리 읽기가 `->readahead()`로 다시 파일시스템에 채워 달라고 요청하고(③), ext4는 블록 매핑 계층으로 디스크 위치를 찾은 뒤(④) bio를 만들어 `submit_bio()`로 블록 계층에 넘긴다(⑤). I/O가 끝나면 완료 처리에서 `folio_end_read()`가 folio를 최신 상태로 표시하고 잠금을 풀며, 기다리던 `filemap_read()`가 데이터를 사용자 버퍼로 복사한다.

쓰기는 방향이 반대다. `ext4_buffered_write_iter()`가 부르는 `generic_perform_write()`는 `->write_begin()`으로 쓸 folio를 준비하고(③) 사용자 데이터를 복사한 다음 `->write_end()`로 더티 표시를 한다. 반복마다 `balance_dirty_pages_ratelimited()`로 더티 양을 점검해, 너무 많으면 쓰는 프로세스를 잠시 재운다(⑥). 디스크 기록은 write(2)가 돌아간 뒤 flusher 워크 `wb_workfn()`이 `do_writepages()`로 `->writepages()`를 부르면서 일어나고(⑦), 이후 경로는 읽기와 같이 ④·⑤를 지난다.

이 그룹에서 읽어야 할 핵심은 **페이지 캐시가 두 번 파일시스템을 부른다**는 점이다. 한 번은 사용자의 요청을 받을 때(①), 한 번은 캐시를 채우거나 비울 때(③·⑦)다. 파일시스템은 위에서 내려오는 요청과 아래에서 올라오는 요청을 모두 연산 테이블로 받는다.

<!-- BEGIN:edges-A -->
| # | 방향 | 종류 | 의미 | 근거(7.3.6 소스 위치) |
|---:|---|---|---|---|
| 1 | [FS-07](fs-07-file-io-path.md) → [FS-01](fs-01-vfs-object-model.md) | ops 디스패치 | f_op->read_iter() / ->write_iter() 디스패치 (read(2)·write(2)) | `new_sync_read()` → `->read_iter()` `fs/read_write.c:493`<br>`new_sync_write()` → `->write_iter()` `fs/read_write.c:595`<br>ext4_file_operations.read_iter = `ext4_file_read_iter()` `fs/ext4/file.c:132` (테이블 `fs/ext4/file.c:1037`) |
| 2 | [FS-13](fs-13-ext4-jbd2.md) → [MM-08](mm-08-page-cache.md) | 직접 호출 | generic_file_read_iter() → filemap_read() / generic_perform_write() | `ext4_file_read_iter()` → `generic_file_read_iter()` `fs/ext4/file.c:149`<br>`generic_file_read_iter()` → `filemap_read()` `mm/filemap.c:3027`<br>`ext4_buffered_write_iter()` → `generic_perform_write()` `fs/ext4/file.c:354`<br>단위 간 직접 호출(FS-13 → MM-08): 함수 쌍 77개 · 호출 지점 99곳 |
| 3 | [MM-08](mm-08-page-cache.md) → [FS-13](fs-13-ext4-jbd2.md) | ops 디스패치 | a_ops->readahead() / ->read_folio() / ->write_begin() 디스패치 | `read_pages()` → `->readahead()` `mm/readahead.c:174`<br>`read_pages()` → `->read_folio()` `mm/readahead.c:184`<br>`generic_perform_write()` → `->write_begin()` `mm/filemap.c:4374`<br>ext4_aops.readahead = `ext4_readahead()` `fs/ext4/readpage.c:342` (테이블 `fs/ext4/inode.c:3951`)<br>ext4_aops.read_folio = `ext4_read_folio()` `fs/ext4/readpage.c:321` (테이블 `fs/ext4/inode.c:3950`) |
| 4 | [FS-13](fs-13-ext4-jbd2.md) → [FS-08](fs-08-block-mapping.md) | 직접 호출 | ext4 → buffer_head · mpage · iomap (블록 매핑·bio 생성) | 단위 간 직접 호출(FS-13 → FS-08): 함수 쌍 148개 · 호출 지점 189곳<br>`ext4_dio_read_iter()` → `iomap_dio_rw()` `fs/ext4/file.c:96` |
| 5 | [FS-08](fs-08-block-mapping.md) → 블록 계층(범위 밖) | 직접 호출 | submit_bio() → blk_mq_submit_bio() (블록 계층으로 bio 제출) | `__submit_bio()` → `blk_mq_submit_bio()` `block/blk-core.c:672`<br>`mpage_bio_submit_read()` → `submit_bio()` `fs/mpage.c:73`<br>단위 간 직접 호출(FS-08 → 블록 계층): 함수 쌍 55개 · 호출 지점 55곳 |
| 6 | [MM-08](mm-08-page-cache.md) → [FS-09](fs-09-writeback.md) | 직접 호출 | balance_dirty_pages_ratelimited() (쓰기 시 더티 스로틀링) | `generic_perform_write()` → `balance_dirty_pages_ratelimited()` `mm/filemap.c:4366`<br>단위 간 직접 호출(MM-08 → FS-09): 함수 쌍 25개 · 호출 지점 25곳 |
| 7 | [FS-09](fs-09-writeback.md) → [FS-13](fs-13-ext4-jbd2.md) | ops 디스패치 | wb_workfn() … do_writepages() → a_ops->writepages() | `do_writepages()` → `->writepages()` `mm/page-writeback.c:2562`<br>`write_inode()` → `->write_inode()` `fs/fs-writeback.c:1629`<br>ext4_aops.writepages = `ext4_writepages()` `fs/ext4/inode.c:3016` (테이블 `fs/ext4/inode.c:3952`)<br>ext4_sops.write_inode = `ext4_write_inode()` `fs/ext4/inode.c:5882` (테이블 `fs/ext4/super.c:1689`)<br>`wb_workfn()` `fs/fs-writeback.c:2501` (정의) |
<!-- END:edges-A -->

### 4.2 B. 페이지 폴트 (⑧~⑫)

매핑되지 않은 주소에 사용자 프로그램이 접근하면 x86 예외 진입점 `exc_page_fault()`에서 `handle_page_fault()`와 `do_user_addr_fault()`를 거쳐 공통 코드 `handle_mm_fault()`에 도착한다(⑧). 폴트 처리기는 먼저 `lock_vma_under_rcu()`로 해당 VMA 하나만 잠그는 per-VMA 락을 시도하고, 실패하면 주소 공간 전체의 mmap_lock을 잡는 느린 경로로 다시 시도한다(⑨). 파일 매핑이면 `->fault()`(대부분 `filemap_fault()`)가 페이지 캐시에서 folio를 찾거나 읽어 오고, `->map_pages()`로 주변 페이지의 PTE까지 미리 채운다(⑩). 익명 페이지를 새로 만들거나 COW로 복사하면 그 folio를 `folio_add_new_anon_rmap()`으로 역매핑에 등록한다(⑪). THP가 허용된 정렬 구간이나 hugetlb VMA는 각각 `do_huge_pmd_anonymous_page()`와 `hugetlb_fault()`로 갈라진다(⑫).

⑩이 파선이라는 점에 주목하자. 폴트 처리기는 파일시스템을 모른다. VMA에 걸린 `vm_operations_struct`가 무엇이냐에 따라 ext4의 페이지 캐시 폴트가 될 수도, shmem의 폴트가 될 수도, 장치 드라이버의 특수 매핑이 될 수도 있다.

<!-- BEGIN:edges-B -->
| # | 방향 | 종류 | 의미 | 근거(7.3.6 소스 위치) |
|---:|---|---|---|---|
| 8 | 사용자 공간 → [MM-06](mm-06-page-table-fault.md) | 직접 호출 | #PF: exc_page_fault() → do_user_addr_fault() → handle_mm_fault() | `do_user_addr_fault()` → `handle_mm_fault()` `arch/x86/mm/fault.c:1343`<br>`handle_page_fault()` → `do_user_addr_fault()` `arch/x86/mm/fault.c:1482`<br>`exc_page_fault()` → `handle_page_fault()` `arch/x86/mm/fault.c:1535` |
| 9 | [MM-06](mm-06-page-table-fault.md) → [MM-05](mm-05-address-space-vma.md) | 직접 호출 | lock_vma_under_rcu() (per-VMA 락, 실패 시 mmap_lock) | `do_user_addr_fault()` → `lock_vma_under_rcu()` `arch/x86/mm/fault.c:1334`<br>단위 간 직접 호출(MM-06 → MM-05): 함수 쌍 20개 · 호출 지점 25곳 |
| 10 | [MM-06](mm-06-page-table-fault.md) → [MM-08](mm-08-page-cache.md) | ops 디스패치 | vm_ops->fault() = filemap_fault(), ->map_pages() (fault-around) | `__do_fault()` → `->fault()` `mm/memory.c:5608`<br>`do_fault_around()` → `->map_pages()` `mm/memory.c:6001`<br>generic_file_vm_ops.fault = `filemap_fault()` `mm/filemap.c:3554` (테이블 `mm/filemap.c:4033`)<br>ext4_file_vm_ops.fault = `filemap_fault()` `mm/filemap.c:3554` (테이블 `fs/ext4/file.c:875`) |
| 11 | [MM-06](mm-06-page-table-fault.md) → [MM-07](mm-07-rmap.md) | 직접 호출 | folio_add_new_anon_rmap() (새 익명 folio의 역매핑 등록) | `wp_page_copy()` → `folio_add_new_anon_rmap()` `mm/memory.c:4088`<br>단위 간 직접 호출(MM-06 → MM-07): 함수 쌍 14개 · 호출 지점 16곳 |
| 12 | [MM-06](mm-06-page-table-fault.md) → [MM-11](mm-11-hugepages.md) | 직접 호출 | do_huge_pmd_anonymous_page() / hugetlb_fault() | `create_huge_pmd()` → `do_huge_pmd_anonymous_page()` `mm/memory.c:6421`<br>`handle_mm_fault()` → `hugetlb_fault()` `mm/memory.c:6915`<br>단위 간 직접 호출(MM-06 → MM-11): 함수 쌍 27개 · 호출 지점 27곳 |
<!-- END:edges-B -->

### 4.3 C. 메모리 압박 (⑬~㉕)

할당이 존의 워터마크 아래로 떨어지면 버디 할당자는 먼저 `wakeup_kswapd()`로 노드의 kswapd를 깨워 백그라운드 회수를 맡긴다(⑬). 그래도 할당할 수 없으면 슬로우패스 `__alloc_pages_slowpath()`가 직접 컴팩션 `try_to_compact_pages()`(㉒)와 직접 회수 `try_to_free_pages()`(⑭)를 시도하고, 끝내 진전이 없으면 `out_of_memory()`로 OOM 킬러를 부른다(㉑).

회수(MM-09)는 LRU에서 고른 folio마다 `folio_referenced()`로 최근 접근 여부를 확인하고 `try_to_unmap()`으로 모든 매핑을 끊는데, 둘 다 역매핑(MM-07)이 있어야 가능하다(⑮). 매핑이 끊긴 익명 folio는 `folio_alloc_swap()`으로 스왑 슬롯을 받아 `swap_writeout()`으로 내보내고(⑯), 스왑 계층은 `submit_bio()`로 블록 I/O를 낸다(㉔). 깨끗한 파일 folio는 `__filemap_remove_folio()`로 페이지 캐시에서 바로 빠지고(⑰), 회수가 더티 folio에 막히면 `wakeup_flusher_threads()`로 라이트백을 재촉한다(⑱).

folio가 아닌 커널 캐시는 shrinker가 줄인다. 슈퍼블록마다 등록된 `super_cache_scan()`이 해당 파일시스템의 dentry와 inode 캐시를 축소한다(⑲). memcg 한도에 걸린 충전은 `try_to_free_mem_cgroup_pages()`로 그 cgroup 안에서만 회수하며, 회수 코드는 `mem_cgroup_iter()`로 cgroup 계층을 순회해 어느 cgroup의 LRU를 얼마나 훑을지 정한다(⑳). 컴팩션과 NUMA 밸런싱은 folio를 다른 위치로 옮기는데, 이때 매핑을 마이그레이션 항목으로 바꾸는 `try_to_migrate()`(㉓)와 실제로 옮기는 `migrate_pages()`(㉕)를 공유한다.

이 그룹은 그림에서 가장 많은 화살표를 가진다. 메모리 압박 대응은 mm의 거의 모든 단위와 VFS의 캐시(dcache·icache·페이지 캐시)를 동시에 건드리는 **전역 협력 작업**이기 때문이다.

<!-- BEGIN:edges-C -->
| # | 방향 | 종류 | 의미 | 근거(7.3.6 소스 위치) |
|---:|---|---|---|---|
| 13 | [MM-02](mm-02-page-allocator.md) → [MM-09](mm-09-reclaim.md) | 비동기 깨우기 | wakeup_kswapd() (워터마크 미달 → kswapd() 깨움) | `wake_all_kswapds()` → `wakeup_kswapd()` `mm/page_alloc.c:4525`<br>`rmqueue()` → `wakeup_kswapd()` `mm/page_alloc.c:3449`<br>`kswapd()` `mm/vmscan.c:7502` (정의) |
| 14 | [MM-02](mm-02-page-allocator.md) → [MM-09](mm-09-reclaim.md) | 직접 호출 | try_to_free_pages() (할당 슬로우패스의 직접 회수) | `__perform_reclaim()` → `try_to_free_pages()` `mm/page_alloc.c:4459`<br>단위 간 직접 호출(MM-02 → MM-09): 함수 쌍 10개 · 호출 지점 10곳 |
| 15 | [MM-09](mm-09-reclaim.md) → [MM-07](mm-07-rmap.md) | 직접 호출 | folio_referenced() / try_to_unmap() | `folio_check_references()` → `folio_referenced()` `mm/vmscan.c:873`<br>`shrink_folio_list()` → `try_to_unmap()` `mm/vmscan.c:1346`<br>단위 간 직접 호출(MM-09 → MM-07): 함수 쌍 5개 · 호출 지점 6곳 |
| 16 | [MM-09](mm-09-reclaim.md) → [MM-10](mm-10-swap.md) | 직접 호출 | folio_alloc_swap() / swap_writeout() (익명 folio 스왑 아웃) | `shrink_folio_list()` → `folio_alloc_swap()` `mm/vmscan.c:1279`<br>`pageout()` → `swap_writeout()` `mm/vmscan.c:660`<br>단위 간 직접 호출(MM-09 → MM-10): 함수 쌍 5개 · 호출 지점 6곳 |
| 17 | [MM-09](mm-09-reclaim.md) → [MM-08](mm-08-page-cache.md) | 직접 호출 | __filemap_remove_folio() (클린 파일 folio를 캐시에서 제거) | `__remove_mapping()` → `__filemap_remove_folio()` `mm/vmscan.c:762`<br>단위 간 직접 호출(MM-09 → MM-08): 함수 쌍 14개 · 호출 지점 19곳 |
| 18 | [MM-09](mm-09-reclaim.md) → [FS-09](fs-09-writeback.md) | 비동기 깨우기 | wakeup_flusher_threads() (더티 folio 적체 시 flusher 깨움) | `handle_reclaim_writeback()` → `wakeup_flusher_threads()` `mm/vmscan.c:1956`<br>단위 간 직접 호출(MM-09 → FS-09): 함수 쌍 5개 · 호출 지점 5곳 |
| 19 | [MM-09](mm-09-reclaim.md) → [FS-02](fs-02-mount.md) | ops 디스패치 | shrinker ->scan_objects() = super_cache_scan() → dcache·icache 축소 | `do_shrink_slab()` → `->scan_objects()` `mm/shrinker.c:445`<br>`fs/super.c:388` `s->s_shrink->scan_objects = super_cache_scan;`<br>`super_cache_scan()` → `prune_dcache_sb()` `fs/super.c:225`<br>`super_cache_scan()` → `prune_icache_sb()` `fs/super.c:227` |
| 20 | [MM-14](mm-14-memcg-oom.md) ↔ [MM-09](mm-09-reclaim.md) | 직접 호출 | try_to_free_mem_cgroup_pages() ↔ mem_cgroup_iter() (memcg 회수) | `try_charge_memcg()` → `try_to_free_mem_cgroup_pages()` `mm/memcontrol.c:2734`<br>`shrink_node_memcgs()` → `mem_cgroup_iter()` `mm/vmscan.c:6191`<br>단위 간 직접 호출(MM-14 → MM-09): 함수 쌍 26개 · 호출 지점 26곳<br>단위 간 직접 호출(MM-09 → MM-14): 함수 쌍 71개 · 호출 지점 112곳 |
| 21 | [MM-02](mm-02-page-allocator.md) → [MM-14](mm-14-memcg-oom.md) | 직접 호출 | out_of_memory() (OOM 킬러 → oom_reaper()) | `__alloc_pages_may_oom()` → `out_of_memory()` `mm/page_alloc.c:4128`<br>단위 간 직접 호출(MM-02 → MM-14): 함수 쌍 5개 · 호출 지점 5곳<br>`oom_reaper()` `mm/oom_kill.c:634` (정의) |
| 22 | [MM-02](mm-02-page-allocator.md) → [MM-12](mm-12-compaction-migration.md) | 직접 호출 | try_to_compact_pages() (직접 컴팩션; 백그라운드는 kcompactd()) | `__alloc_pages_direct_compact()` → `try_to_compact_pages()` `mm/page_alloc.c:4191`<br>단위 간 직접 호출(MM-02 → MM-12): 함수 쌍 14개 · 호출 지점 14곳<br>`kcompactd()` `mm/compaction.c:3194` (정의) |
| 23 | [MM-12](mm-12-compaction-migration.md) → [MM-07](mm-07-rmap.md) | 직접 호출 | try_to_migrate() (마이그레이션 전 매핑 해제) | `migrate_folio_unmap()` → `try_to_migrate()` `mm/migrate.c:1337`<br>단위 간 직접 호출(MM-12 → MM-07): 함수 쌍 17개 · 호출 지점 18곳 |
| 24 | [MM-10](mm-10-swap.md) → 블록 계층(범위 밖) | 직접 호출 | swap_bdev_submit_write() → submit_bio() (스왑 I/O) | `swap_bdev_submit_write()` → `submit_bio()` `mm/page_io.c:605`<br>`swap_bdev_submit_read()` → `submit_bio()` `mm/page_io.c:631`<br>`swap_writeout()` → `__swap_writepage()` `mm/page_io.c:249` |
| 25 | [MM-13](mm-13-numa-tiering.md) → [MM-12](mm-12-compaction-migration.md) | 직접 호출 | migrate_pages() (mbind(2)·NUMA 정책·티어 이동) | `do_mbind()` → `migrate_pages()` `mm/mempolicy.c:1616`<br>단위 간 직접 호출(MM-13 → MM-12): 함수 쌍 6개 · 호출 지점 6곳 |
<!-- END:edges-C -->

### 4.4 D. 이름 공간·열기·exec (㉖~㉞)

open(2)은 `do_sys_openat2()`가 플래그를 해석한 뒤 `do_file_open()` → `path_openat()`으로 경로 탐색을 시작한다(㉖). 경로의 각 성분은 먼저 RCU 아래에서 `__d_lookup_rcu()`로 dcache를 조회하고, 캐시에 없으면 `d_alloc_parallel()`로 새 dentry를 만든 뒤(㉗) 파일시스템의 `->lookup()`을 불러 디스크에서 찾는다(㉙). dentry는 inode에 대한 참조를 쥐고 있다가 사라질 때 `iput()`으로 돌려준다(㉘). 마운트는 `vfs_get_tree()`가 `->get_tree()`로 파일시스템에 슈퍼블록 구성을 맡긴다(㉚).

execve(2)는 VFS와 mm이 직접 만나는 지점이다. 새 주소 공간에 `create_init_stack_vma()`로 스택 VMA를 만들고(㉛), `kernel_read()`로 실행 파일의 첫 부분을 읽어(㉜) 어느 바이너리 포맷 처리기가 맡을지 고른다. 이벤트 fd와 파이프처럼 파일 객체를 새로 만드는 시스템 콜은 `fd_install()`로 fd를 설치하고(㉝), 읽기·쓰기 경로의 `fsnotify_access()` 같은 훅은 변경 알림 계층으로 이벤트를 보낸다(㉞).

<!-- BEGIN:edges-D -->
| # | 방향 | 종류 | 의미 | 근거(7.3.6 소스 위치) |
|---:|---|---|---|---|
| 26 | [FS-06](fs-06-file-fd.md) → [FS-03](fs-03-path-lookup.md) | 직접 호출 | open(2): do_sys_openat2() → do_file_open() → path_openat() | `do_sys_openat2()` → `do_file_open()` `fs/open.c:1418`<br>`do_file_open()` → `path_openat()` `fs/namei.c:5034`<br>단위 간 직접 호출(FS-06 → FS-03): 함수 쌍 31개 · 호출 지점 31곳 |
| 27 | [FS-03](fs-03-path-lookup.md) → [FS-04](fs-04-dcache.md) | 직접 호출 | __d_lookup_rcu() / d_alloc_parallel() | `lookup_fast()` → `__d_lookup_rcu()` `fs/namei.c:1860`<br>`__lookup_slow()` → `d_alloc_parallel()` `fs/namei.c:1910`<br>단위 간 직접 호출(FS-03 → FS-04): 함수 쌍 55개 · 호출 지점 71곳 |
| 28 | [FS-04](fs-04-dcache.md) → [FS-05](fs-05-inode.md) | 직접 호출 | iput() (dentry가 inode 참조를 반납) | `dentry_unlink_inode()` → `iput()` `fs/dcache.c:491`<br>단위 간 직접 호출(FS-04 → FS-05): 함수 쌍 8개 · 호출 지점 10곳 |
| 29 | [FS-03](fs-03-path-lookup.md) → [FS-01](fs-01-vfs-object-model.md) | ops 디스패치 | i_op->lookup() / ->atomic_open() / ->create() 디스패치 | `__lookup_slow()` → `->lookup()` `fs/namei.c:1925`<br>`atomic_open()` → `->atomic_open()` `fs/namei.c:4373`<br>`vfs_create()` → `->create()` `fs/namei.c:4203`<br>ext4_dir_inode_operations.lookup = `ext4_lookup()` `fs/ext4/namei.c:1762` (테이블 `fs/ext4/namei.c:4227`) |
| 30 | [FS-02](fs-02-mount.md) → [FS-01](fs-01-vfs-object-model.md) | ops 디스패치 | ->get_tree() 디스패치 (마운트: vfs_get_tree()) | `vfs_get_tree()` → `->get_tree()` `fs/super.c:1881`<br>ext4_context_ops.get_tree = `ext4_get_tree()` `fs/ext4/super.c:5903` (테이블 `fs/ext4/super.c:127`) |
| 31 | [FS-15](fs-15-exec-binfmt.md) → [MM-05](mm-05-address-space-vma.md) | 직접 호출 | create_init_stack_vma() (execve(2): 새 mm의 스택 VMA) | `bprm_mm_init()` → `create_init_stack_vma()` `fs/exec.c:279`<br>단위 간 직접 호출(FS-15 → MM-05): 함수 쌍 11개 · 호출 지점 14곳 |
| 32 | [FS-15](fs-15-exec-binfmt.md) → [FS-07](fs-07-file-io-path.md) | 직접 호출 | kernel_read() (실행 파일 헤더 읽기) | `prepare_binprm()` → `kernel_read()` `fs/exec.c:1721`<br>단위 간 직접 호출(FS-15 → FS-07): 함수 쌍 13개 · 호출 지점 15곳 |
| 33 | [FS-11](fs-11-event-files.md) → [FS-06](fs-06-file-fd.md) | 직접 호출 | fd_install() (pipe2(2) 등이 새 fd 설치) | `do_pipe2()` → `fd_install()` `fs/pipe.c:1129`<br>단위 간 직접 호출(FS-11 → FS-06): 함수 쌍 29개 · 호출 지점 40곳 |
| 34 | [FS-07](fs-07-file-io-path.md) → [FS-10](fs-10-locks-notify.md) | 직접 호출 | fsnotify_access() (읽기 이벤트 알림) | `vfs_read()` → `fsnotify_access()` `fs/read_write.c:577` |
<!-- END:edges-D -->

### 4.5 E. 커널 메모리 할당·부팅 (㉟~㊲)

커널 내부 할당자들은 모두 버디 위에 서 있다. SLUB은 새 슬랩을 만들거나 큰 kmalloc을 처리할 때 `__alloc_frozen_pages_noprof()`로 페이지를 받고 `free_frozen_pages()`로 돌려준다(㉟). vmalloc은 `alloc_pages_node_noprof()`로 받은 흩어진 페이지들을 연속된 가상 주소에 매핑한다(㊱). 그 버디 할당자는 부팅 중 `memblock_free_all()`에서 시작해 `memblock_free_pages()` → `__free_pages_core()`로 memblock이 관리하던 빈 메모리를 넘겨받으면서 비로소 동작한다(㊲).

<!-- BEGIN:edges-E -->
| # | 방향 | 종류 | 의미 | 근거(7.3.6 소스 위치) |
|---:|---|---|---|---|
| 35 | [MM-03](mm-03-slab-allocator.md) → [MM-02](mm-02-page-allocator.md) | 직접 호출 | __alloc_frozen_pages_noprof() / free_frozen_pages() (슬랩·대형 kmalloc 페이지) | `___kmalloc_large_node()` → `__alloc_frozen_pages_noprof()` `mm/slub.c:5355`<br>`__free_slab()` → `free_frozen_pages()` `mm/slub.c:3527`<br>단위 간 직접 호출(MM-03 → MM-02): 함수 쌍 7개 · 호출 지점 8곳 |
| 36 | [MM-04](mm-04-vmalloc-percpu.md) → [MM-02](mm-02-page-allocator.md) | 직접 호출 | alloc_pages_node_noprof() (vmalloc 영역의 실제 페이지) | `vm_area_alloc_pages()` → `alloc_pages_node_noprof()` `mm/vmalloc.c:3691`<br>단위 간 직접 호출(MM-04 → MM-02): 함수 쌍 8개 · 호출 지점 13곳 |
| 37 | [MM-01](mm-01-physical-memory.md) → [MM-02](mm-02-page-allocator.md) | 직접 호출 | memblock_free_pages() → __free_pages_core() (부팅 시 버디로 이양) | `memblock_free_pages()` → `__free_pages_core()` `mm/mm_init.c:2423`<br>`mm_core_init()` → `memblock_free_all()` `mm/mm_init.c:2666`<br>단위 간 직접 호출(MM-01 → MM-02): 함수 쌍 23개 · 호출 지점 24곳 |
<!-- END:edges-E -->

## 5. 연산 테이블: VFS와 파일시스템의 계약

<!-- check-ignore: scan_objects -->
<!-- shrinker의 ->scan_objects는 shrinker_alloc() 이후 런타임에 대입되므로 정적 ops 색인에 없다. 근거는 표의 대입 위치(fs/super.c) 참조. -->

그림의 파선 화살표는 모두 연산 테이블 디스패치다. 공통 코드는 `struct file_operations`, `struct inode_operations`, `struct super_operations`, `struct address_space_operations`, `struct vm_operations_struct` 같은 함수 포인터 테이블만 알고, 실제 구현은 객체를 만든 파일시스템이 채워 넣는다. 아래 표는 이 책에서 자주 나오는 필드를 골라 **누가 부르는지**(디스패치 위치), **ext4는 무엇을 넣는지**, **색인된 트리 전체에서 이 필드에 대입된 서로 다른 함수가 몇 개인지**를 보여 준다. 구현 수는 drivers/·net/를 뺀 색인 범위에서 센 값이므로 실제 커널 전체보다 작다.

<!-- BEGIN:ops -->
| 연산 테이블 · 필드 | 디스패치 지점 (VFS·mm 공통 코드) | ext4 구현 | 구현 함수 수 | 다루는 장 |
|---|---|---|---:|---|
| `struct file_operations` · `->read_iter()` | `new_sync_read()` `fs/read_write.c:493`<br>`vfs_iocb_iter_read()` `fs/read_write.c:889` | `ext4_file_read_iter()` `fs/ext4/file.c:132` | 45 | [FS-07](fs-07-file-io-path.md) |
| `struct file_operations` · `->write_iter()` | `new_sync_write()` `fs/read_write.c:595` | `ext4_file_write_iter()` `fs/ext4/file.c:766` | 39 | [FS-07](fs-07-file-io-path.md) |
| `struct file_operations` · `->mmap_prepare()` | `vfs_mmap_prepare()` `include/linux/fs.h:2073` | `ext4_file_mmap_prepare()` `fs/ext4/file.c:880` | 29 | [MM-05](mm-05-address-space-vma.md) |
| `struct inode_operations` · `->lookup()` | `__lookup_slow()` `fs/namei.c:1925`<br>`lookup_open()` `fs/namei.c:4534` | `ext4_lookup()` `fs/ext4/namei.c:1762` | 72 | [FS-03](fs-03-path-lookup.md) |
| `struct inode_operations` · `->create()` | `vfs_create()` `fs/namei.c:4203` | `ext4_create()` `fs/ext4/namei.c:2815` | 44 | [FS-03](fs-03-path-lookup.md) |
| `struct super_operations` · `->evict_inode()` | `evict()` `fs/inode.c:821` | `ext4_evict_inode()` `fs/ext4/inode.c:169` | 46 | [FS-05](fs-05-inode.md) |
| `struct super_operations` · `->write_inode()` | `write_inode()` `fs/fs-writeback.c:1629` | `ext4_write_inode()` `fs/ext4/inode.c:5882` | 28 | [FS-09](fs-09-writeback.md) |
| `struct fs_context_operations` · `->get_tree()` | `vfs_get_tree()` `fs/super.c:1881` | `ext4_get_tree()` `fs/ext4/super.c:5903` | 75 | [FS-02](fs-02-mount.md) |
| `struct address_space_operations` · `->readahead()` | `read_pages()` `mm/readahead.c:174` | `ext4_readahead()` `fs/ext4/readpage.c:342` | 27 | [MM-08](mm-08-page-cache.md) |
| `struct address_space_operations` · `->read_folio()` | `read_pages()` `mm/readahead.c:184` | `ext4_read_folio()` `fs/ext4/readpage.c:321` | 57 | [MM-08](mm-08-page-cache.md) |
| `struct address_space_operations` · `->write_begin()` | `generic_perform_write()` `mm/filemap.c:4374` | `ext4_da_write_begin()` `fs/ext4/inode.c:3125` | 28 | [MM-08](mm-08-page-cache.md) |
| `struct address_space_operations` · `->dirty_folio()` | `folio_mark_dirty()` `mm/page-writeback.c:2792` | `ext4_dirty_folio()` `fs/ext4/inode.c:3935` | 16 | [FS-09](fs-09-writeback.md) |
| `struct address_space_operations` · `->writepages()` | `do_writepages()` `mm/page-writeback.c:2562` | `ext4_writepages()` `fs/ext4/inode.c:3016` | 46 | [FS-09](fs-09-writeback.md) |
| `struct vm_operations_struct` · `->fault()` | `__do_fault()` `mm/memory.c:5608` | `filemap_fault()` `mm/filemap.c:3554` | 22 | [MM-06](mm-06-page-table-fault.md) |
| `struct vm_operations_struct` · `->map_pages()` | `do_fault_around()` `mm/memory.c:6001` | `filemap_map_pages()` `mm/filemap.c:3899` | 2 | [MM-06](mm-06-page-table-fault.md) |
| `struct vm_operations_struct` · `->page_mkwrite()` | `do_page_mkwrite()` `mm/memory.c:3826` | `ext4_page_mkwrite()` `fs/ext4/inode.c:6894` | 23 | [MM-06](mm-06-page-table-fault.md) |
| `struct linux_binfmt` · `->load_binary()` | `search_binary_handler()` `fs/exec.c:1782` | `load_elf_binary()` `fs/binfmt_elf.c:829` | 5 | [FS-15](fs-15-exec-binfmt.md) |
| `struct shrinker` · `->scan_objects()` | `do_shrink_slab()` `mm/shrinker.c:445` | `super_cache_scan()` `fs/super.c:181` (`fs/super.c:388`에서 대입) | 런타임 등록 | [MM-09](mm-09-reclaim.md) |
<!-- END:ops -->

표에서 두 가지를 읽을 수 있다. 첫째, `->lookup()`과 `->get_tree()`처럼 파일시스템마다 다를 수밖에 없는 필드는 구현이 70개를 넘지만, `->map_pages()`처럼 거의 모든 파일시스템이 공통 구현(`filemap_map_pages()`)을 그대로 쓰는 필드도 있다. 공통 구현을 라이브러리로 제공하고 파일시스템이 필요할 때만 바꾸게 하는 것이 VFS의 기본 설계다. 둘째, shrinker는 정적 테이블이 아니라 실행 중에 `shrinker_alloc()`으로 만든 객체에 콜백을 대입하므로 색인의 정적 대입 집계에 잡히지 않는다.

## 6. 비동기 실행 주체

mm과 fs의 많은 일은 시스템 콜이나 폴트를 처리하는 스레드가 아니라 별도의 커널 스레드와 워크큐에서 일어난다. 요청하는 쪽은 "깨우기"만 하고 바로 돌아가므로, 이 실행 주체들을 모르면 성능 문제를 추적할 때 원인이 어디서 왔는지 놓치기 쉽다. 아래 표의 "깨우는 쪽"은 소스에서 확인한 대표 호출이다.

<!-- BEGIN:async -->
| 실행 주체 | 형태 | 본체 함수 | 깨우거나 예약하는 대표 지점 | 다루는 장 |
|---|---|---|---|---|
| kswapd | 노드별 커널 스레드 | `kswapd()` `mm/vmscan.c:7502` | `wake_all_kswapds()` → `wakeup_kswapd()` `mm/page_alloc.c:4525`<br>`rmqueue()` → `wakeup_kswapd()` `mm/page_alloc.c:3449` | [MM-09](mm-09-reclaim.md) |
| kcompactd | 노드별 커널 스레드 | `kcompactd()` `mm/compaction.c:3194` | `wakeup_kswapd()` → `wakeup_kcompactd()` `mm/vmscan.c:7618`<br>`balance_pgdat()` → `wakeup_kcompactd()` `mm/vmscan.c:7364` | [MM-12](mm-12-compaction-migration.md) |
| khugepaged | 커널 스레드(1개) | `khugepaged()` `mm/khugepaged.c:3081` | `hugepage_init()` → `start_stop_khugepaged()` `mm/huge_memory.c:1130`<br>`enabled_store()` → `start_stop_khugepaged()` `mm/huge_memory.c:498` | [MM-11](mm-11-hugepages.md) |
| oom_reaper | 커널 스레드(1개) | `oom_reaper()` `mm/oom_kill.c:634` | `__oom_kill_process()` → `queue_oom_reaper()` `mm/oom_kill.c:987` | [MM-14](mm-14-memcg-oom.md) |
| ksmd | 커널 스레드(1개) | `ksm_scan_thread()` `mm/ksm.c:2848` | `run_store()` → `wake_up_interruptible()` `mm/ksm.c:3629` | [MM-15](mm-15-shmem-misc.md) |
| kdamond | DAMON 컨텍스트별 커널 스레드 | `kdamond_fn()` `mm/damon/core.c:3846` | `damon_sysfs_turn_damon_on()` → `damon_start()` `mm/damon/sysfs.c:2267` | [MM-13](mm-13-numa-tiering.md) |
| vmstat | CPU별 지연 워크 | `vmstat_update()` `mm/vmstat.c:2055` | `init_mm_internals()` → `start_shepherd_timer()` `mm/vmstat.c:2307` | [MM-01](mm-01-physical-memory.md) |
| LRU 배치 drain | CPU별 워크 | `lru_add_drain_per_cpu()` `mm/folio.c:751` | `lru_add_drain_all()` → `__lru_add_drain_all()` `mm/folio.c:875` | [MM-09](mm-09-reclaim.md) |
| zswap 축소 | 워크 | `shrink_worker()` `mm/zswap.c:1319` | `zswap_store()` → `zswap_check_limits()` `mm/zswap.c:1516` | [MM-10](mm-10-swap.md) |
| memcg high 회수 | memcg별 워크 | `high_work_func()` `mm/memcontrol.c:2417` | `try_charge_memcg()` → `schedule_work()` `mm/memcontrol.c:2836` | [MM-14](mm-14-memcg-oom.md) |
| vmalloc 지연 해제 | 워크 | `drain_vmap_area_work()` `mm/vmalloc.c:2449` | `free_unmap_vmap_area()` → `free_vmap_area_noflush()` `mm/vmalloc.c:2501` | [MM-04](mm-04-vmalloc-percpu.md) |
| percpu 청크 균형 | 워크 | `pcpu_balance_workfn()` `mm/percpu.c:2205` | `pcpu_alloc_noprof()` → `pcpu_schedule_balance_work()` `mm/percpu.c:1870` | [MM-04](mm-04-vmalloc-percpu.md) |
| flusher | bdi_writeback별 지연 워크 | `wb_workfn()` `fs/fs-writeback.c:2501` | `balance_dirty_pages()` → `wb_start_background_writeback()` `mm/page-writeback.c:1831`<br>`__mark_inode_dirty()` → `wb_wakeup_delayed()` `fs/fs-writeback.c:2845`<br>`handle_reclaim_writeback()` → `wakeup_flusher_threads()` `mm/vmscan.c:1956` | [FS-09](fs-09-writeback.md) |
| jbd2 커밋 | 저널별 커널 스레드 | `kjournald2()` `fs/jbd2/journal.c:159` | `jbd2_log_start_commit()` → `__jbd2_log_start_commit()` `fs/jbd2/journal.c:486` | [FS-13](fs-13-ext4-jbd2.md) |
| ext4 lazyinit | 커널 스레드(1개) | `ext4_lazyinit_thread()` `fs/ext4/super.c:3863` | `ext4_register_li_request()` → `ext4_run_lazyinit_thread()` `fs/ext4/super.c:4121` | [FS-13](fs-13-ext4-jbd2.md) |
<!-- END:async -->

이 중 그림에 화살표로 그린 것은 kswapd(⑬)와 flusher(⑦·⑱)뿐이다. 나머지는 해당 장에서 다룬다. 이 실행 주체들이 서로를 깨우는 사슬도 있다. 예를 들어 kswapd는 고차 할당을 위해 회수를 마친 뒤 `wakeup_kcompactd()`로 kcompactd를 깨우고, 회수가 더티 folio에 막히면 flusher를 깨운다.

## 7. 소스로 본 의존 관계: 상호참조 히트맵

그림 1은 사람이 고른 대표 경로다. 이것이 실제 코드의 의존 관계를 얼마나 대표하는지 확인하기 위해, 색인된 직접 호출 전부를 단위 사이의 행렬로 집계했다. 방법은 다음과 같다.

1. 모든 소스 파일을 30개 단위(와 범위 밖 그룹)에 배정한다.
2. 호출 지점마다 호출된 함수의 정의를 찾아, 호출하는 쪽 단위와 정의된 쪽 단위를 잇는다. 정의가 여러 곳이라 하나로 정할 수 없는 호출은 제외한다.
3. 헤더의 static inline 도우미는 어느 단위의 "서비스"라기보다 공용 도구이므로 히트맵에서는 제외하고, .c 파일에 정의된 비정적 함수(다른 단위가 부를 수 있는 API) 호출만 센다.
4. 칸의 값은 호출 지점 수가 아니라 서로 다른 (호출자, 피호출자) 쌍의 수다. 한 함수를 여러 번 부르는 반복이 숫자를 부풀리지 않게 하기 위해서다.

<!-- BEGIN:xref-stats -->
> 분석 규모 — 직접 호출 548,356건 중 다른 단위의 out-of-line 함수를 부르는 호출 57,717건(api 행렬). 이 책의 30개 단위끼리만 보면 서로 다른 단위 쌍 451개 사이에 함수 쌍 7,103개가 있다.
<!-- END:xref-stats -->

[![단위 간 상호참조 히트맵](diagrams/xref-heatmap.svg)](diagrams/xref-heatmap.svg)

*그림 2. 단위 간 API 호출 히트맵. 행이 호출하는 단위, 열이 호출되는 단위다. 진할수록 서로 다른 호출 쌍이 많다.*

아래 표는 단위 쌍을 호출 쌍 수 순으로 정렬한 상위 20개와 각 쌍에서 가장 많이 불린 함수다.

<!-- BEGIN:xref-top -->
| 순위 | 호출하는 단위 → 호출받는 단위 | 함수 쌍 | 호출 지점 | 피호출 함수 수 | 많이 불리는 함수(호출하는 함수 수) |
|---:|---|---:|---:|---:|---|
| 1 | [FS-14](fs-14-stacking-network-security.md) → [MM-03](mm-03-slab-allocator.md) | 219 | 286 | 6 | `kfree()`(181), `kmem_cache_destroy()`(10), `kmem_cache_free()`(10) |
| 2 | [FS-14](fs-14-stacking-network-security.md) → [FS-05](fs-05-inode.md) | 164 | 178 | 66 | `iput()`(26), `file_remove_privs()`(7), `file_update_time()`(7) |
| 3 | [FS-13](fs-13-ext4-jbd2.md) → [FS-05](fs-05-inode.md) | 161 | 189 | 53 | `iput()`(35), `inode_set_ctime_current()`(18), `unlock_new_inode()`(9) |
| 4 | [FS-14](fs-14-stacking-network-security.md) → [FS-04](fs-04-dcache.md) | 149 | 213 | 28 | `dput()`(78), `dget_parent()`(15), `d_drop()`(5) |
| 5 | [FS-13](fs-13-ext4-jbd2.md) → [FS-08](fs-08-block-mapping.md) | 148 | 189 | 45 | `unlock_buffer()`(44), `__brelse()`(9), `bh_submit()`(7) |
| 6 | [FS-13](fs-13-ext4-jbd2.md) → [MM-03](mm-03-slab-allocator.md) | 145 | 195 | 4 | `kfree()`(81), `kmem_cache_free()`(29), `kmem_cache_destroy()`(19) |
| 7 | [FS-12](fs-12-pseudo-fs.md) → [MM-03](mm-03-slab-allocator.md) | 136 | 171 | 4 | `kfree()`(107), `kvfree()`(15), `kmem_cache_free()`(11) |
| 8 | [FS-12](fs-12-pseudo-fs.md) → [FS-05](fs-05-inode.md) | 125 | 136 | 36 | `new_inode()`(14), `iput()`(11), `inc_nlink()`(10) |
| 9 | [MM-15](mm-15-shmem-misc.md) → [MM-03](mm-03-slab-allocator.md) | 114 | 144 | 12 | `kfree()`(67), `kmem_cache_destroy()`(14), `kmem_cache_free()`(14) |
| 10 | [FS-12](fs-12-pseudo-fs.md) → [FS-04](fs-04-dcache.md) | 105 | 113 | 24 | `dput()`(22), `d_make_persistent()`(18), `d_splice_alias_ops()`(8) |
| 11 | [MM-15](mm-15-shmem-misc.md) → [MM-04](mm-04-vmalloc-percpu.md) | 104 | 116 | 27 | `page_address()`(23), `mempool_free()`(14), `mempool_exit()`(12) |
| 12 | [MM-15](mm-15-shmem-misc.md) → [MM-06](mm-06-page-table-fault.md) | 102 | 110 | 50 | `pte_offset_map_lock()`(12), `walk_page_range_vma()`(9), `tlb_finish_mmu()`(6) |
| 13 | [FS-13](fs-13-ext4-jbd2.md) → [FS-14](fs-14-stacking-network-security.md) | 101 | 113 | 60 | `dquot_initialize()`(21), `dquot_free_inode()`(5), `dquot_drop()`(3) |
| 14 | [FS-12](fs-12-pseudo-fs.md) → [FS-01](fs-01-vfs-object-model.md) | 90 | 93 | 25 | `simple_read_from_buffer()`(16), `simple_inode_init_ts()`(14), `simple_release_fs()`(8) |
| 15 | [MM-11](mm-11-hugepages.md) → [MM-06](mm-06-page-table-fault.md) | 88 | 92 | 40 | `pgtable_trans_huge_deposit()`(8), `pmd_mkwrite()`(6), `pgtable_trans_huge_withdraw()`(5) |
| 16 | [MM-15](mm-15-shmem-misc.md) → [MM-08](mm-08-page-cache.md) | 86 | 108 | 31 | `folio_unlock()`(34), `filemap_remove_folio()`(5), `xas_get_order()`(5) |
| 17 | [MM-13](mm-13-numa-tiering.md) → [MM-03](mm-03-slab-allocator.md) | 82 | 116 | 3 | `kfree()`(77), `kmem_cache_free()`(4), `kvfree()`(1) |
| 18 | [FS-14](fs-14-stacking-network-security.md) → [FS-03](fs-03-path-lookup.md) | 82 | 93 | 34 | `end_renaming()`(8), `path_put()`(6), `start_removing_dentry()`(6) |
| 19 | [FS-14](fs-14-stacking-network-security.md) → [FS-02](fs-02-mount.md) | 81 | 81 | 38 | `mnt_drop_write()`(6), `mnt_want_write()`(6), `unregister_filesystem()`(6) |
| 20 | [MM-13](mm-13-numa-tiering.md) → [FS-12](fs-12-pseudo-fs.md) | 80 | 90 | 3 | `sysfs_emit()`(77), `sysfs_create_group()`(2), `sysfs_emit_at()`(1) |
<!-- END:xref-top -->

표와 히트맵에서 세 가지를 읽을 수 있다.

**첫째, 모두가 쓰는 공용 서비스가 있다.** 슬랩 할당자(MM-03)는 나머지 29개 단위 가운데 28개가 부른다(부르지 않는 단위는 MM-08 하나뿐이다). MM-04도 28개 단위가 부르는데, 이 단위가 `kstrdup()`이나 kvmalloc 계열 같은 범용 도우미를 모은 mm/util.c를 포함하기 때문이다. VFS 쪽에서는 inode(FS-05, 20개 단위), 페이지 캐시(MM-08, 21개 단위), 그리고 커널 상태를 파일로 내보내는 의사 파일시스템(FS-12, 23개 단위)이 공용 서비스 역할을 한다. 상위 20개 쌍의 대표 함수가 `kfree()`, `iput()`, `dput()`, `sysfs_emit()` 같은 해제·참조 반납·출력 함수로 채워진 것도 같은 이유다.

**둘째, 의존 방향이 비대칭이다.** 30개 단위만 보면 fs → mm 함수 쌍은 1,325개인데 mm → fs는 649개이고, 그중 302개는 `sysfs_emit()`·`seq_printf()` 같은 FS-12의 출력 인터페이스 호출이다. 나머지 347개 가운데 198개(57%)는 MM-15(shmem/tmpfs·memfd·userfaultfd 등)와 MM-11(hugetlbfs)처럼 mm 안에서 파일시스템이나 파일 객체를 만드는 코드가 부른 것이다. 즉 **mm의 핵심 경로는 파일시스템 함수를 이름으로 부르지 않는다.** 파일 데이터가 필요하면 `->read_folio()`, `->writepages()`, `->fault()` 같은 연산 테이블을 거치고(그림의 파선 ③·⑦·⑩), 파일시스템 캐시를 줄일 때도 shrinker 콜백을 거친다(⑲). 함수 포인터 호출은 이 행렬에 잡히지 않으므로, "fs가 위, mm이 아래"라는 계층 구조가 소스의 직접 호출 방향에 그대로 드러난 셈이다. 연산 테이블 디스패치는 §5의 표와 [부록 C](appendix-c-xref-matrix.md)에서 따로 집계했다.

**셋째, 가장자리 단위가 가장 많이 부른다.** 다른 단위를 가장 많이 부르는 쪽은 FS-14(1,064쌍, 21개 단위), FS-13(779쌍), MM-15(782쌍, 24개 단위), FS-12(697쌍)처럼 계층의 가장자리에서 여러 서비스를 조합하는 단위다. 이 책이 다루지 않는 나머지 파일시스템들(xfs·btrfs·NFS 등)이 30개 단위를 부르는 쌍은 10,521개로, 30개 단위끼리 주고받는 전체(7,103쌍)보다 많다. VFS와 mm의 공통 코드가 수십 개 파일시스템의 라이브러리 역할을 한다는 것을 숫자로 보여 준다.

그림 1과 히트맵은 서로를 보완한다. 히트맵은 "누가 누구에게 얼마나 넓게 의존하는가"를, 그림 1은 "어떤 경로가 기능적으로 중요한가"를 보여 준다. 예를 들어 MM-11 → MM-06(88쌍)이나 MM-15 → MM-06(102쌍)처럼 히트맵에서 진하지만 그림에 없는 관계는 THP와 madvise·userfaultfd가 페이지 테이블 도우미를 직접 다루는 관계로, 각 장에서 설명한다.

## 8. 읽는 순서 안내

각 장은 독립적으로 읽을 수 있게 썼지만, 관심사에 따라 다음 순서를 권한다.

| 관심사 | 권장 순서 |
|---|---|
| 파일 하나를 읽고 쓰는 전 과정 | [FS-06](fs-06-file-fd.md) → [FS-03](fs-03-path-lookup.md) → [FS-07](fs-07-file-io-path.md) → [MM-08](mm-08-page-cache.md) → [FS-08](fs-08-block-mapping.md) → [FS-09](fs-09-writeback.md) → [FS-13](fs-13-ext4-jbd2.md) |
| 프로세스 메모리와 폴트 | [MM-05](mm-05-address-space-vma.md) → [MM-06](mm-06-page-table-fault.md) → [MM-07](mm-07-rmap.md) → [MM-11](mm-11-hugepages.md) → [MM-15](mm-15-shmem-misc.md) |
| 메모리가 부족할 때 | [MM-02](mm-02-page-allocator.md) → [MM-09](mm-09-reclaim.md) → [MM-10](mm-10-swap.md) → [MM-14](mm-14-memcg-oom.md) → [MM-12](mm-12-compaction-migration.md) → [MM-13](mm-13-numa-tiering.md) |
| 커널 내부 메모리 할당 | [MM-01](mm-01-physical-memory.md) → [MM-02](mm-02-page-allocator.md) → [MM-03](mm-03-slab-allocator.md) → [MM-04](mm-04-vmalloc-percpu.md) |
| 파일시스템의 구조와 구현 | [FS-01](fs-01-vfs-object-model.md) → [FS-02](fs-02-mount.md) → [FS-04](fs-04-dcache.md) → [FS-05](fs-05-inode.md) → [FS-13](fs-13-ext4-jbd2.md) → [FS-12](fs-12-pseudo-fs.md) → [FS-14](fs-14-stacking-network-security.md) |
| 시스템 콜 인터페이스 | [FS-06](fs-06-file-fd.md) → [FS-07](fs-07-file-io-path.md) → [FS-10](fs-10-locks-notify.md) → [FS-11](fs-11-event-files.md) → [FS-15](fs-15-exec-binfmt.md) |

여러 단위를 한꺼번에 가로지르는 시나리오(파일 읽기 한 번, 폴트 한 번, 메모리 부족 한 번을 처음부터 끝까지)와 단위 사이의 잠금 순서는 [기능 간 상호작용](90-interactions.md) 장에서 다시 묶어 설명한다.

## 9. 정리

- mm과 VFS는 **페이지 캐시**에서 만난다. 데이터는 mm의 folio에 담기고, 그 folio를 채우고 비우는 일은 파일시스템이 연산 테이블을 통해 한다.
- VFS는 시스템 콜이라는 **명시적 문**으로, mm은 페이지 폴트라는 **암묵적 문**으로 주로 진입한다. mm의 실제 작업 대부분은 요청 시점이 아니라 접근 시점에 일어난다.
- 단위 사이의 결합은 직접 호출, 연산 테이블 디스패치, 비동기 깨우기의 세 가지다. VFS와 파일시스템 사이는 거의 항상 연산 테이블이고, mm 내부는 대부분 직접 호출이다.
- 메모리 압박 대응은 회수·스왑·컴팩션·memcg·shrinker가 함께 움직이는 전역 작업이며, VFS의 캐시까지 회수 대상에 포함한다.
- 커널의 모든 메모리 할당은 결국 버디 할당자로 모이고, 버디 할당자는 부팅 때 memblock에서 메모리를 넘겨받는다.
