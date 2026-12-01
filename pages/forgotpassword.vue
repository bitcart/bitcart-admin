<template>
  <v-row align="center" justify="center">
    <v-col cols="12" sm="8" md="4">
      <v-form ref="form" @submit.prevent="resetpassword">
        <v-card class="elevation-12">
          <v-toolbar color="primary" dark flat>
            <v-spacer />
            <v-toolbar-title>Reset your password</v-toolbar-title>
            <div class="flex-grow-1" />
          </v-toolbar>
          <v-card-text>
            <div v-if="!code">
              <p class="text-subtitle-1">
                Enter your email address to receive a password reset link:
              </p>
              <v-text-field
                id="email"
                v-model="email"
                :rules="[rules.required, rules.email]"
                :error-messages="errors"
                label="Email"
                name="email"
                prepend-icon="email"
                type="email"
              />
              <universal-captcha
                ref="captcha"
                v-model="captchaCode"
                action="forgot_password"
              />
            </div>
            <div v-else>
              <v-text-field
                id="password"
                v-model="password"
                :rules="[rules.required, rules.min]"
                label="Password"
                name="password"
                prepend-icon="lock"
                type="password"
              />
              <v-text-field
                id="password2"
                v-model="repeat_password"
                :rules="[rules.required, rules.min, rules.match]"
                label="Repeat Password"
                name="password2"
                prepend-icon="lock"
                type="password"
              />
              <v-switch v-model="logoutAll" label="Logout all devices?" />
              <v-text-field
                v-if="tfaTypes.includes('totp')"
                id="totp_code"
                v-model="totpCode"
                label="2FA or recovery code"
                name="totp_code"
                prepend-icon="lock"
                autocomplete="one-time-code"
              />
              <v-btn
                v-if="tfaTypes.includes('fido2')"
                color="primary"
                :loading="loading"
                @click="useSecurityKey"
                >Use security key</v-btn
              >
            </div>
            <p
              v-if="detail"
              :class="{ 'red--text': error, 'green--text': !error }"
            >
              {{ detail }}
            </p>
            <UIExtensionSlot name="forgetpassword_form_extra" :code="code" />
          </v-card-text>
          <v-card-actions class="justify-center">
            <v-btn
              v-if="!code"
              type="submit"
              color="primary"
              :loading="loading"
            >
              Send password reset email</v-btn
            >
            <v-btn v-else type="submit" color="primary" :loading="loading">
              Reset password</v-btn
            >
          </v-card-actions>
        </v-card>
      </v-form>
      <onion-text-field />
    </v-col>
  </v-row>
</template>

<script>
import OnionTextField from "@/components/OnionTextField"
import UIExtensionSlot from "@/components/UIExtensionSlot.vue"
import UniversalCaptcha from "@/components/UniversalCaptcha.vue"
import {
  get,
  parseRequestOptionsFromJSON,
} from "@/utils/webauthn-json.browser-ponyfill.js"

export default {
  auth: "guest",
  components: {
    OnionTextField,
    UIExtensionSlot,
    UniversalCaptcha,
  },
  asyncData({ route }) {
    return { code: route.query.code }
  },
  data() {
    return {
      email: "",
      rules: {
        ...this.$utils.rules,
        match: (v) =>
          this.password === this.repeat_password || "Passwords must match",
      },
      errors: [],
      captchaCode: "",
      loading: false,
      detail: "",
      password: "",
      repeat_password: "",
      logoutAll: true,
      error: false,
      tfaTypes: [],
      totpCode: "",
    }
  },
  methods: {
    start() {
      if (!this.$refs.form.validate()) return false
      this.detail = ""
      this.error = false
      this.loading = true
      return true
    },
    showSuccess(detail) {
      this.loading = false
      this.detail = detail
    },
    showError(err) {
      const detail = err.response?.data?.detail
      this.loading = false
      this.error = true
      this.detail = detail?.message || detail || err.message
      if (detail?.tfa_types) this.tfaTypes = detail.tfa_types
    },
    resetpassword() {
      if (this.code) {
        this.finalize(this.totpCode ? { totp_code: this.totpCode } : {})
        return
      }
      if (!this.start()) return
      this.$axios
        .post("/users/reset_password", {
          email: this.email,
          captcha_code: this.captchaCode,
        })
        .then((r) => this.showSuccess("Password reset email sent"))
        .catch((err) => {
          this.showError(err)
          if (this.$refs.captcha?.handleError(err))
            this.detail = "Failed captcha"
        })
    },
    finalize(secondFactor) {
      if (!this.start()) return
      this.$axios
        .post("/users/reset_password/finalize", {
          code: this.code,
          password: this.password,
          logout_all: this.logoutAll,
          ...secondFactor,
        })
        .then((r) => {
          this.tfaTypes = []
          this.showSuccess("Password reset successfully")
        })
        .catch(this.showError)
    },
    async useSecurityKey() {
      if (!window.PublicKeyCredential) {
        this.error = true
        this.detail = "Your browser does not support FIDO2/WebAuthN"
        return
      }
      if (!this.start()) return
      const authHost = window.location.hostname
      try {
        const { data } = await this.$axios.post(
          "/users/reset_password/fido2/begin",
          { code: this.code, auth_host: authHost }
        )
        const response = await get(parseRequestOptionsFromJSON(data))
        this.finalize({
          fido2: { auth_host: authHost, credential: response.toJSON() },
        })
      } catch (e) {
        this.showError(e)
      }
    },
  },
}
</script>
