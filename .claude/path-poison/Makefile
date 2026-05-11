# PATH poison stubs for enforcing absolute binary paths.
# When enabled, bare binary calls (e.g., "grep") fail with
# an error directing the chatbot to use the full path.
# When disabled (default), stubs pass through to the real binary.

POISON_DIR := $(dir $(abspath $(lastword $(MAKEFILE_LIST))))

.PHONY: enable disable status list

enable:
	@/usr/bin/touch "$(POISON_DIR).enabled"
	@echo "PATH poison ENABLED. Bare binary calls will fail."

disable:
	@/bin/rm -f "$(POISON_DIR).enabled"
	@echo "PATH poison DISABLED. Bare binary calls pass through."

status:
	@if [ -f "$(POISON_DIR).enabled" ]; then \
		echo "PATH poison is ENABLED."; \
	else \
		echo "PATH poison is DISABLED (default)."; \
	fi

list:
	@for stub in "$(POISON_DIR)bin"/*; do \
		name=$$(/usr/bin/basename "$$stub"); \
		real=$$(/usr/bin/grep '^exec ' "$$stub" 2>/dev/null | /usr/bin/sed 's/^exec //' | /usr/bin/sed 's/ ".*//'); \
		if [ -n "$$real" ]; then \
			printf "%-10s -> %s\n" "$$name" "$$real"; \
		else \
			printf "%-10s (always fails)\n" "$$name"; \
		fi; \
	done
