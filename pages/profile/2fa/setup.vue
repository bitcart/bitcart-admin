<template>
  <div>
    <v-snackbar v-model="showSnackbar" :timeout="2500" color="success" bottom>
      <v-icon>mdi-content-copy</v-icon>
      Successfully copied recovery codes to clipboard!
    </v-snackbar>
    <div v-if="recoveryCodes.length > 0">
      <v-alert type="warning" dense text>
        <p class="text-h6">Put those codes in a safe place</p>
        If you lose your device and don't have the recovery codes you will lose
        access to your account.
      </v-alert>
      <ul>
        <li v-for="recoveryCode in recoveryCodes" :key="recoveryCode">
          <code>{{ recoveryCode }}</code>
        </li>
      </ul>
      <v-btn color="primary" class="mt-3" @click="copyCodes"
        >Copy to clipboard</v-btn
      >
      <v-btn color="primary" class="mt-3" @click="$router.push('/profile')"
        >I wrote down my recovery codes</v-btn
      >
    </div>
    <div v-else>
      <h1>Enable Authenticator</h1>
      <v-progress-circular
        v-if="loading"
        indeterminate
        color="primary"
        class="my-4"
      />
      <div v-else-if="setupError">
        <v-alert type="error" text>{{ setupError }}</v-alert>
        <p v-if="verificationSent" class="green--text">
          Verification email sent
        </p>
        <p v-if="verificationError" class="error--text">
          {{ verificationError }}
        </p>
        <v-btn
          v-if="needsVerification"
          color="primary"
          :loading="sendingVerification"
          @click="resendVerificationEmail"
          >Re-send verification email</v-btn
        >
        <v-btn text to="/profile">Back to profile</v-btn>
      </div>
      <template v-else>
        <p>To use an authenticator app go through the following steps:</p>
        <ol>
          <li>
            Download a two-factor authenticator app like …
            <ul>
              <li>
                Authy for
                <a
                  href="https://play.google.com/store/apps/details?id=com.authy.authy"
                  rel="noreferrer noopener"
                  target="_blank"
                  >Android</a
                >
                or
                <a
                  href="https://apps.apple.com/us/app/authy/id494168017"
                  rel="noreferrer noopener"
                  target="_blank"
                  >iOS</a
                >
              </li>
              <li>
                Microsoft Authenticator for
                <a
                  href="https://play.google.com/store/apps/details?id=com.azure.authenticator"
                  rel="noreferrer noopener"
                  target="_blank"
                  >Android</a
                >
                or
                <a
                  href="https://apps.apple.com/us/app/microsoft-authenticator/id983156458"
                  rel="noreferrer noopener"
                  target="_blank"
                  >iOS</a
                >
              </li>
              <li>
                Google Authenticator for
                <a
                  href="https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2"
                  rel="noreferrer noopener"
                  target="_blank"
                  >Android</a
                >
                or
                <a
                  href="https://apps.apple.com/us/app/google-authenticator/id388497605"
                  rel="noreferrer noopener"
                  target="_blank"
                  >iOS</a
                >
              </li>
            </ul>
          </li>
          <li>
            Scan the QR Code or enter the following key into your two-factor
            authenticator app:<br />
            <code>{{ totpKey }}</code>
            <qrcode
              v-if="totpUrl"
              :options="{ width: 240 }"
              :value="totpUrl"
              tag="v-img"
              class="py-3 d-flex justify-start"
            />
          </li>
          <li>
            Your two-factor authenticator app will provide you with a unique
            code. Enter the code in the confirmation box below.
          </li>
        </ol>
        <v-form ref="verifyForm" @submit.prevent="verifyCode">
          <v-text-field
            v-model="password"
            label="Password"
            :rules="[rules.required]"
            :error-messages="passwordErrors"
            type="password"
            @input="passwordErrors = []"
          />
          <v-text-field
            id="tfa_code"
            v-model="code"
            label="Verification code"
            :error-messages="errors"
            class="pb-2"
            type="text"
            name="tfa_code"
            inputmode="numeric"
            pattern="[0-9]*"
            autocomplete="one-time-code"
            @input="errors = []"
          />
          <v-btn color="primary" type="submit">Verify</v-btn>
        </v-form>
      </template>
    </div>
  </div>
</template>
<script>
export default {
  layout: "profile",
  data() {
    return {
      code: "",
      password: "",
      totpKey: "",
      totpUrl: "",
      errors: [],
      passwordErrors: [],
      loading: true,
      setupError: "",
      needsVerification: false,
      sendingVerification: false,
      verificationSent: false,
      verificationError: "",
      recoveryCodes: [],
      showSnackbar: false,
      rules: this.$utils.rules,
    }
  },
  mounted() {
    this.$axios
      .get("/users/2fa/totp/setup")
      .then((r) => {
        this.totpKey = r.data.key
        this.totpUrl = r.data.url
      })
      .catch((e) => {
        this.setupError = e.response?.data?.detail || e.message
        this.needsVerification = e.response?.status === 403
      })
      .finally(() => {
        this.loading = false
      })
  },
  methods: {
    resendVerificationEmail() {
      this.sendingVerification = true
      this.verificationSent = false
      this.verificationError = ""
      this.$axios
        .post("/users/verify", { email: this.$auth.user.email })
        .then(() => {
          this.verificationSent = true
        })
        .catch((e) => {
          this.verificationError = e.response?.data?.detail || e.message
        })
        .finally(() => {
          this.sendingVerification = false
        })
    },
    verifyCode() {
      if (!this.$refs.verifyForm.validate()) return
      this.errors = []
      this.passwordErrors = []
      this.$axios
        .post("/users/2fa/totp/verify", {
          code: this.code,
          password: this.password,
        })
        .then((r) => {
          this.recoveryCodes = r.data
          this.$auth.fetchUser()
        })
        .catch((e) => {
          const detail = e.response?.data?.detail || e.message
          if (detail === "Invalid password") this.passwordErrors = [detail]
          else this.errors = [detail]
        })
    },
    copyCodes() {
      this.$utils.copyToClipboard(this.recoveryCodes.join("\n"))
      this.showSnackbar = true
    },
  },
}
</script>
