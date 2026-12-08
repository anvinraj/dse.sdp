# Copyright 2025 Robert Bosch GmbH
#
# SPDX-License-Identifier: Apache-2.0

DSE_BUILDER_IMAGE ?= ghcr.io/boschglobal/dse-builder:latest
DSE_REPORT_IMAGE ?= ghcr.io/boschglobal/dse-report:latest
DSE_SIMER_IMAGE ?= ghcr.io/boschglobal/dse-simer:latest

REPO_ROOT := $(shell git rev-parse --show-toplevel)
PROJDIR := /repo/$(shell git rev-parse --show-prefix)
export PACKAGE_VERSION=0.0.1
default: build

.PHONY: build
build:
	docker run -it --rm \
		--user $$(id -u):$$(id -g) \
		--group-add $$(stat -c '%g' /var/run/docker.sock) \
		--volume $$(pwd):/workdir \
		--volume $(REPO_ROOT):/repo \
		--volume /mnt/c/Users/NUZ2KOR/Desktop/SDP/ext_enhmt/dse.sdp:/mnt/c/Users/NUZ2KOR/Desktop/SDP/ext_enhmt/dse.sdp \
		--workdir $(PROJDIR) \
		-e HOME=/workdir \
		-e PROJDIR=$(PROJDIR) \
		-e WORKDIR=$(PROJDIR) \
		-e ENTRYWORKDIR=$$(pwd) \
		-e WORKDIR=$(PROJDIR) \
		-e AR_USER -e AR_TOKEN -e GHE_USER -e GHE_TOKEN -e GHE_PAT \
		-v /var/run/docker.sock:/var/run/docker.sock \
		$(DSE_BUILDER_IMAGE) simple.dse

.PHONY: report
report:
	docker run -it --rm \
		--volume $$(pwd)/out/sim:/sim \
		$(DSE_REPORT_IMAGE) report /sim

.PHONY: simer
simer:
	docker run -it --rm \
		--volume $$(pwd)/out/sim:/sim \
		$(DSE_SIMER_IMAGE) 
# 		-gdb simple -tmux -logger 2 -timeout 5 
# 

.PHONY: clean
clean:
	@if [ -d out/ ]; then find ./out -mindepth 1 -maxdepth 1 ! -name downloads -exec rm -rf {} +; fi

.PHONY: cleanall
cleanall: clean
	@rm -rf out


export GHE_USER=nuz2kor
export AR_USER=nuz2kor@bosch.com
export GHE_TOKEN=ghp_KitFddd
export GHE_PAT=ghp_KitFddd
export AR_TOKEN=cmVmdGtsss
export DSE_DOCKER_REPO=artifactory.boschdevcloud.com/lab000141-emthacks-docker-local
export DSE_PYPI_REPO=artifactory.boschdevcloud.com/artifactory/api/pypi/lab000141-emthacks-pypi-local/simple
export PIP_EXTRA_INDEX_URL=https://$AR_USER:$AR_TOKEN@$DSE_PYPI_REPO
export PATH=/usr/bin:$PATH
export PATH=/bin:$PATH