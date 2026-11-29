<script setup>
import { useDisplay } from "vuetify";
const { mobile } = useDisplay();
import { ref, onMounted, watch } from "vue";
import { toast } from "vue3-toastify";
import "vue3-toastify/dist/index.css";
import { useRouter } from "vue-router";
const router = useRouter();

const conference_abbr = import.meta.env.VITE_CONFERENCE_ABBREVIATION;

const data_consent_statement = `I hereby consent to the <b>collection, processing and use of my personal data</b> as it is described in the privacy policy.`;
const media_consent_statement = `Do you consent to the <b>publication and display of images and sound recordings</b> of yourself without a time limit, as described in the privacy policy?`;
const organizers_notice_statement = `Would you also like to <b>register for the free evening events</b>? By selecting Yes, you confirm that you understand that these events are organized by MUNOL e.V. and not by the Thomas-Mann-Schule.`;

const props = defineProps({
  data_consent_time: String,
  data_consent_ip: String,
  media_consent_time: String,
  media_consent_ip: String,
  organizers_notice_time: String,
  organizers_notice_ip: String,
});

const emit = defineEmits([
  "update:data_consent_time",
  "update:data_consent_ip",
  "update:media_consent_time",
  "update:media_consent_ip",
  "update:organizers_notice_time",
  "update:organizers_notice_ip",
]);

// Distinguish an existing consent loaded from the parent from a new local choice.
let dataConsentEditedLocally = false;

const updateDataProtectionConsent = (value) => {
  dataConsentEditedLocally = true;
  if (value) {
    //consent given
    fetch("https://api.ipify.org?format=json")
      .then((response) => response.json())
      .then((data) => {
        emit("update:data_consent_time", new Date().toISOString());
        emit("update:data_consent_ip", data.ip);
      })
      .catch((error) => {
        console.error("Error fetching IP address:", error);
        emit("update:data_consent_time", new Date().toISOString());
        emit("update:data_consent_ip", null);
      });
  } else {
    //consent removed
    emit("update:data_consent_time", null);
    emit("update:data_consent_ip", null);
  }
};

let mediaConsentRequestId = 0;

const updateMediaConsent = (value) => {
  const requestId = ++mediaConsentRequestId;
  if (value) {
    //consent given
    fetch("https://api.ipify.org?format=json")
      .then((response) => response.json())
      .then((data) => {
        if (requestId !== mediaConsentRequestId) return;
        emit("update:media_consent_time", new Date().toISOString());
        emit("update:media_consent_ip", data.ip);
      })
      .catch((error) => {
        if (requestId !== mediaConsentRequestId) return;
        console.error("Error fetching IP address:", error);
        alert(error);
        emit("update:media_consent_time", new Date().toISOString());
        emit("update:media_consent_ip", null);
      });
  } else {
    //consent removed
    emit("update:media_consent_time", null);
    emit("update:media_consent_ip", null);
  }
};

let organizersNoticeRequestId = 0;

const updateOrganizersNotice = (value) => {
  const requestId = ++organizersNoticeRequestId;
  if (value) {
    //consent given
    fetch("https://api.ipify.org?format=json")
      .then((response) => response.json())
      .then((data) => {
        if (requestId !== organizersNoticeRequestId) return;
        emit("update:organizers_notice_time", new Date().toISOString());
        emit("update:organizers_notice_ip", data.ip);
      })
      .catch((error) => {
        if (requestId !== organizersNoticeRequestId) return;
        console.error("Error fetching IP address:", error);
        alert(error);
        emit("update:organizers_notice_time", new Date().toISOString());
        emit("update:organizers_notice_ip", null);
      });
  } else {
    //consent removed
    emit("update:organizers_notice_time", null);
    emit("update:organizers_notice_ip", null);
  }
};

const consent_dialog = ref(true);

// null = unanswered (only in the initial dialog); true = Yes; false = No.
// A missing timestamp on a returning registration means No.
const initialChoice = (time) =>
  time != null ? true : props.data_consent_time != null ? false : null;

const organizersNoticeChoice = ref(initialChoice(props.organizers_notice_time));
const mediaConsentChoice = ref(initialChoice(props.media_consent_time));

// Both the regular form and the dialog update the same local choice.
const setOrganizersNoticeChoice = (value) => {
  if (typeof value !== "boolean") return;
  organizersNoticeChoice.value = value;
  updateOrganizersNotice(value);
};

const setMediaConsentChoice = (value) => {
  if (typeof value !== "boolean") return;
  mediaConsentChoice.value = value;
  updateMediaConsent(value);
};

// Restore existing values if the parent loads the registration asynchronously.
// Never reset an already answered question to null.
watch(
  () => props.organizers_notice_time,
  (time) => {
    if (time != null || organizersNoticeChoice.value !== null) {
      organizersNoticeChoice.value = time != null;
    }
  },
);

watch(
  () => props.media_consent_time,
  (time) => {
    if (time != null || mediaConsentChoice.value !== null) {
      mediaConsentChoice.value = time != null;
    }
  },
);

const restoreStoredChoices = () => {
  organizersNoticeChoice.value ??= props.organizers_notice_time != null;
  mediaConsentChoice.value ??= props.media_consent_time != null;
};

const formatConsentDate = (time) =>
  new Date(time).toLocaleDateString("en-GB", {
    weekday: "long",
    year: "numeric",
    month: "long",
    day: "numeric",
    hour: "2-digit",
    minute: "2-digit",
    hour12: "h12",
  });

const consentLabel = (question, time, type) =>
  time
    ? `${question} (${type} given on ${formatConsentDate(time)})`
    : `${question} (${type} not given)`;

const submitConsentDialog = () => {
  // Both questions must be answered, but either answer is valid.
  if (organizersNoticeChoice.value === null || mediaConsentChoice.value === null) {
    return;
  }

  if (props.data_consent_time != null) {
    consent_dialog.value = false;
  } else {
    // Show extra toast that explains that asking the conference managers is an option or accepting the data protection.
    toast(
      `<p>While giving consent to data processing is voluntary and thus not necessary for participating in ${conference_abbr}, it makes organizing the conference much easier. So please reconsider accepting the data processing regulation.</p><br><p>In case you do not want to accept the regulations or revoke your consent, please contact the conference managers to figure out a way to participate in ${conference_abbr}.</p>`,
      {
        autoClose: false,
        type: "info",
        position: "bottom-center",
        dangerouslyHTMLString: true,
      },
    );
  }
};

onMounted(() => {
  // if delegate has already given consent,
  if (props.data_consent_time != null) {
    restoreStoredChoices();
    consent_dialog.value = false; //no need to open dialog
  } else {
    consent_dialog.value = true; //otherwise, show consent dialog
  }
});

watch(
  () => props.data_consent_time,
  (newVal, oldVal) => {
    if (newVal != null && !dataConsentEditedLocally) {
      // An existing registration may have been loaded after mounting.
      restoreStoredChoices();
    }
    if (newVal === null && oldVal !== null) {
      consent_dialog.value = true;
    }
  },
);
</script>

<template>
  <div>
    <v-checkbox
      v-if="props.data_consent_time"
      :model-value="props.data_consent_time != null"
      @update:modelValue="updateDataProtectionConsent"
      :density="mobile ? 'compact' : 'default'"
      prepend-icon="mdi-shield-check"
      color="primary"
    >
      <template #label>
        <span
          v-html="
            `${data_consent_statement} (Consent given on ${new Date(
              props.data_consent_time,
            ).toLocaleDateString('en-GB', {
              weekday: 'long',
              year: 'numeric',
              month: 'long',
              day: 'numeric',
              hour: '2-digit',
              minute: '2-digit',
              hour12: 'h12',
            })})`
          "
        ></span>
      </template>
    </v-checkbox>
    <v-checkbox
      v-else
      :model-value="props.data_consent_time != null"
      @update:modelValue="updateDataProtectionConsent"
      :density="mobile ? 'compact' : 'default'"
      prepend-icon="mdi-shield-check"
      color="primary"
    >
      <template #label>
        <span v-html="`${data_consent_statement} (Consent not given)`"></span>
      </template>
    </v-checkbox>
    <v-radio-group
      :model-value="organizersNoticeChoice ?? false"
      @update:modelValue="setOrganizersNoticeChoice"
      prepend-icon="mdi-gavel"
      :density="mobile ? 'compact' : 'default'"
      color="primary"
    >
      <template #label>
        <span
          style="white-space: normal"
          v-html="
            consentLabel(organizers_notice_statement, props.organizers_notice_time, 'Confirmation')
          "
        >
        </span>
      </template>
      <v-radio label="Yes, register me for the evening events" :value="true" />
      <v-radio label="Do not register me for the evening events" :value="false" />
    </v-radio-group>
    <v-radio-group
      :model-value="mediaConsentChoice ?? false"
      @update:modelValue="setMediaConsentChoice"
      prepend-icon="mdi-multimedia"
      :density="mobile ? 'compact' : 'default'"
      color="primary"
    >
      <template #label>
        <span
          style="white-space: normal"
          v-html="consentLabel(media_consent_statement, props.media_consent_time, 'Consent')"
        >
        </span>
      </template>
      <v-radio label="Yes, I give my consent" :value="true" />
      <v-radio label="No, I don't give my consent" :value="false" />
    </v-radio-group>
    <v-input
      prepend-icon="mdi-white"
      direction="horizontal"
      style="margin-bottom: -20px !important"
    >
      <p>
        Here is our
        <a
          :href="router.resolve({ name: 'privacy-policy' }).href"
          target="_blank"
          rel="noopener noreferrer"
        >
          privacy policy</a
        ><v-icon size="x-small">mdi-open-in-new</v-icon>
      </p>
    </v-input>
  </div>
  <!-- Consent dialog -->

  <v-dialog v-model="consent_dialog" width="1000" persistent>
    <v-card>
      <v-card-title>Data Protection Consent</v-card-title>
      <v-card-text>
        <p>
          Dear participant, based on GDPR we need to inform you about our data processing procedures
          prior to letting you enter your data for the registration purposes. Here is our
          <a
            :href="router.resolve({ name: 'privacy-policy' }).href"
            target="_blank"
            rel="noopener noreferrer"
            >privacy policy</a
          ><v-icon size="x-small">mdi-open-in-new</v-icon>
          which describes the processing of data and your rights and our responsibilities. Please
          read through them and if you agree, please give your consent. Please select Yes or No for
          the evening events and media permissions. Please indicate your choices regarding evening
          event registration and media consent. Neither choice is a prerequisite for conference
          participation.
        </p>
        <br />
        <v-checkbox
          v-if="props.data_consent_time"
          :model-value="props.data_consent_time != null"
          @update:modelValue="updateDataProtectionConsent"
          :density="mobile ? 'compact' : 'default'"
          prepend-icon="mdi-shield-check"
          color="primary"
        >
          <template #label>
            <span
              v-html="
                `${data_consent_statement} (Consent given on ${new Date(
                  props.data_consent_time,
                ).toLocaleDateString('en-GB', {
                  weekday: 'long',
                  year: 'numeric',
                  month: 'long',
                  day: 'numeric',
                  hour: '2-digit',
                  minute: '2-digit',
                  hour12: 'h12',
                })})`
              "
            ></span>
          </template>
        </v-checkbox>
        <v-checkbox
          v-else
          :model-value="props.data_consent_time != null"
          @update:modelValue="updateDataProtectionConsent"
          :density="mobile ? 'compact' : 'default'"
          prepend-icon="mdi-shield-check"
          color="primary"
          ><template #label>
            <span v-html="`${data_consent_statement} (Consent not given)`"></span>
          </template>
        </v-checkbox>
        <v-radio-group
          :model-value="organizersNoticeChoice"
          @update:modelValue="setOrganizersNoticeChoice"
          prepend-icon="mdi-gavel"
          :density="mobile ? 'compact' : 'default'"
          color="primary"
        >
          <template #label>
            <span
              style="white-space: normal"
              v-html="
                consentLabel(
                  organizers_notice_statement,
                  props.organizers_notice_time,
                  'Confirmation',
                )
              "
            >
            </span>
          </template>
          <v-radio label="Yes, register me for the evening events" :value="true" />
          <v-radio label="Do not register me for the evening events" :value="false" />
        </v-radio-group>
        <v-radio-group
          :model-value="mediaConsentChoice"
          @update:modelValue="setMediaConsentChoice"
          prepend-icon="mdi-multimedia"
          :density="mobile ? 'compact' : 'default'"
          color="primary"
        >
          <template #label>
            <span
              style="white-space: normal"
              v-html="consentLabel(media_consent_statement, props.media_consent_time, 'Consent')"
            >
            </span>
          </template>
          <v-radio label="Yes, I give my consent" :value="true" />
          <v-radio label="No, I don't give my consent" :value="false" />
        </v-radio-group>
      </v-card-text>
      <v-card-actions>
        <v-spacer></v-spacer>
        <v-btn
          color="primary"
          :disabled="organizersNoticeChoice === null || mediaConsentChoice === null"
          @click="submitConsentDialog()"
        >
          Confirm
        </v-btn>
      </v-card-actions>
    </v-card>
  </v-dialog>
</template>

<style>
:root {
  --toastify-toast-width: 820px;
}

.v-label {
  opacity: 1 !important;
}
</style>
